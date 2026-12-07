# downloadws

`downloadws` is a small command-line helper for downloading files from the
[Apple Developer](https://developer.apple.com/download/all/) website by exact
filename.

It is intentionally narrow: it uses an Apple Developer web session from
[`fastlane spaceauth`](https://docs.fastlane.tools/getting-started/ios/authentication/#storing-a-manually-verified-session-using-spaceauth),
asks Apple's download service for the current download catalog, and either lists
available files or downloads the matching file into the current directory.

## Goals

- List available Apple Developer downloads with their filenames
- Download a specific file by exact filename match
- A short Bash script that humans and LLMs can read top to bottom and understand
- Keep the Apple ID session out of process arguments, where other users of the
  machine can see it
- No dependencies beyond common Unix tools and `jq` for JSON parsing

## Non-goals

- Features beyond listing and downloading files from Apple's download service
- Support for downloading files by attributes other than filename, except exact
  download name as a duplicate-filename disambiguator
- Signing in. `downloadws` uses a session fastlane already has
- Managing Xcode versions. The separate `install-xcode` script installs one
  downloaded Xcode, and that's all

## Why this exists

Apple's developer download pages are authenticated and often awkward to automate.
This script keeps the automation small and explicit:

- authentication comes from `FASTLANE_SESSION`, or the session fastlane saved
- catalog lookup comes from Apple's `downloadws` endpoint
- matching is done by filename
- the selected file is downloaded with `curl`

It does not manage Xcode versions, switch active developer directories, or
replace a full Xcode manager. To install a downloaded Xcode, use this
repository's `install-xcode` (see
[Installing Xcode After Download](#installing-xcode-after-download)) or a tool
like [`xcodes`](https://github.com/XcodesOrg/xcodes).

## Requirements

- macOS or another Unix-like shell environment
- Bash
- `curl`
- `jq`
- `gunzip`
- a valid Apple Developer account with access to the requested download
- an Apple ID session from fastlane: `FASTLANE_SESSION`, or the one fastlane
  saves when you log in

Install the usual command-line dependencies with Homebrew if needed:

```sh
brew install jq fastlane
```

## Install

Install directly from GitHub's raw file URL:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/urcomputeringpal/downloadws/main/downloadws \
  -o ~/.local/bin/downloadws
chmod 0755 ~/.local/bin/downloadws
```

Or clone the repository and put the scripts somewhere on your `PATH`:

```sh
git clone https://github.com/urcomputeringpal/downloadws.git
cd downloadws
mkdir -p ~/.local/bin
install -m 0755 downloadws install-xcode ~/.local/bin/
```

Make sure `~/.local/bin` is on your `PATH`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

After that, run it as:

```sh
downloadws
downloadws "Xcode_16.2.xip"
downloadws --download-name "Xcode 16.2" "Xcode_16.2.xip"
```

If you prefer not to modify your `PATH`, run the checked-out script directly:

```sh
./downloadws
./downloadws "Xcode_16.2.xip"
./downloadws --download-name "Xcode 16.2" "Xcode_16.2.xip"
```

## Authentication

`downloadws` signs in with the `FASTLANE_SESSION` environment variable if it's
set. Otherwise it uses the session fastlane saves when you log in, at
`${SPACESHIP_COOKIE_PATH:-~/.fastlane}/spaceship/$FASTLANE_USER/cookie`. You can
leave `FASTLANE_USER` unset if only one Apple ID has logged in.

Either way, it sends Apple only the cookies `fastlane spaceauth` exports
(`myacinfo`, `DES...` and `dqsid`), not the saved session's cookies for other
Apple sites. It hands them to `curl` in a private temporary file, so they never
show up in a process's arguments.

To generate a `FASTLANE_SESSION`, use
[`fastlane spaceauth`](https://docs.fastlane.tools/getting-started/ios/authentication/#storing-a-manually-verified-session-using-spaceauth):

```sh
fastlane spaceauth -u apple-id@example.com
```

Fastlane will print an export command. Add that value to your shell for the
current session:

```sh
export FASTLANE_SESSION='...'
```

Treat this value like a credential. Do not commit it, paste it into logs, or
share it publicly.

### Downloading on another Mac

`--print-session` prints just the cookies a download needs, in the format
`FASTLANE_SESSION` takes. Pipe it over SSH to download on a Mac that isn't
signed in, without the session touching that Mac's disk or anyone's command
line:

```sh
downloadws --print-session |
  ssh build-mac 'FASTLANE_SESSION=$(cat) downloadws "Xcode_16.2.xip"'
```

## Usage

List available downloads:

```sh
downloadws
```

The output is grouped by Apple download name and includes the filenames for each
download. Once you find the exact file you want, pass that filename as the first
argument:

```sh
downloadws "Xcode_16.2.xip"
```

The script prints the resolved download URL and saves the file in the current
directory.

Filename matching is exact. If Apple lists a file as `Xcode_16.2.xip`, then
`Xcode 16.2.xip` will not match.

Most filenames are unique in Apple's catalog. When they are not, `downloadws`
refuses to guess. It prints every matching Apple download and exits before
downloading anything:

```text
error: multiple downloads found with filename: Xcode_16.2.xip

[1] Xcode 16.2
    date: 12/11/24 10:31
    path: /Developer_Tools/...

[2] Xcode 16.2 Release Candidate
    date: 12/03/24 09:12
    path: /Developer_Tools/...

Re-run with:
  downloadws --download-name "<download name>" "Xcode_16.2.xip"
```

Copy the exact name from the candidate you want and pass it with
`--download-name`:

```sh
downloadws --download-name "Xcode 16.2" "Xcode_16.2.xip"
```

## Installing Xcode After Download

`downloadws` only downloads files. Xcode 27.3 is the last Xcode Apple ships as a
`.xip`. Later releases come as an Apple Encrypted Archive (`.aea`), which
`archiveutil extractXcodeAEA` expands (see the
[Xcode 27.3 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)).
`archiveutil` is in `/usr/bin` on macOS 27.2.

`install-xcode`, adapted from
[`namespacelabs/xcode-install`](https://github.com/namespacelabs/xcode-install),
installs either kind:

```sh
./install-xcode ./Xcode_16.2.xip /Applications/Xcode-16.2.app
```

It expands the archive (with `archiveutil` for an `.aea`, and `unxip` or `xip`
for a `.xip`), checks the app's signature, moves it to the path you give, and
runs `xcodebuild -license accept` and `xcodebuild -runFirstLaunch`. It refuses
to replace an app that's already there. Set `INSTALL_XCODE_SKIP_FIRST_LAUNCH=1`
to leave the first launch for later, since it updates system frameworks that
other Xcodes use too. Select the new Xcode yourself:

```sh
sudo xcode-select -s /Applications/Xcode-16.2.app
```

With `xcodes`, for a `.xip`:

```sh
xcodes install 16.2 --path ./Xcode_16.2.xip
xcodes select 16.2
```

Check the documentation for your installed version of `xcodes`, since command
names and flags can vary by release.

## Examples

Find recent Xcode-related files:

```sh
downloadws | rg 'Xcode|Command Line Tools|Simulator'
```

Download a simulator runtime by exact filename:

```sh
downloadws "iOS_18.2_Simulator_Runtime.dmg"
```

Resume with a fresh session if authentication expires:

```sh
fastlane spaceauth -u apple-id@example.com
export FASTLANE_SESSION='...'
downloadws "Xcode_16.2.xip"
```

## Behavior and Safety

- Existing files are not overwritten. If the target filename already exists in
  the current directory, the script exits without replacing it.
- Duplicate filenames are not guessed. The script exits with matching candidates
  and accepts `--download-name` to choose one.
- Downloaded `.aea`, `.xip` and `.dmg` files are ignored by this repository's
  `.gitignore`.
- The script prints a short diagnostic summary when Apple's response does not
  contain the expected download catalog.
- Apple may change the private download service at any time. If that happens,
  the script may need to be updated.

## Troubleshooting

### `no Apple ID session`

Neither `FASTLANE_SESSION` nor a saved fastlane session was found. Log in with
fastlane, or run `fastlane spaceauth` and export the printed session value:

```sh
fastlane spaceauth -u apple-id@example.com
export FASTLANE_SESSION='...'
```

### `has sessions for several Apple IDs; set FASTLANE_USER`

fastlane has saved sessions for more than one Apple ID. Set `FASTLANE_USER` to
the one to use.

### `failed to extract Apple ID session cookies`

The session wasn't in the format fastlane emits, or had none of the cookies a
download needs. Generate a new session and make sure the full value is assigned
to `FASTLANE_SESSION`.

### `no download found with filename`

Run `downloadws` again and copy the exact filename from the listing. Apple
filenames often use underscores, version numbers, and platform names that are
easy to mistype.

### `multiple downloads found with filename`

The filename exists in more than one Apple download entry, so the script did not
download anything. Look at the numbered candidates, choose the containing Apple
download you want, then copy its exact name into `--download-name`:

```sh
downloadws --download-name "Xcode 16.2" "Xcode_16.2.xip"
```

The filename still comes last. `--download-name` narrows which Apple download
entry to use; it is not a partial search term.

### Authentication or permission errors

Generate a new Fastlane session and confirm that the Apple ID can download the
file from the Apple Developer downloads page in a browser.

## License

MIT. See [LICENSE](LICENSE), which also has the license of
[`namespacelabs/xcode-install`](https://github.com/namespacelabs/xcode-install),
which `install-xcode` is adapted from.
