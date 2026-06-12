# Research: sources/ccache/misc/Makefile.posix-binary-release

## Purpose
This tiny Makefile gives POSIX binary release archives a conventional `make install` interface by forwarding installation to `misc/install.sh`.

## Important APIs/Data Structures
- Variables: `prefix` with default `/usr/local`.
- Targets: `all` and `install`.
- The user-facing contract is the displayed list of supported override variables.

## Control Flow
`all` prints usage text rather than building anything. `install` simply executes `./install.sh`, relying on Make variable exports like `prefix`, `sysconfdir`, or `DESTDIR` to shape installation.

## Dependencies
It depends on `install.sh` living beside the Makefile in the extracted release directory.

## Integration Points
- Copied into POSIX binary release archives by `ci/prepare-release`.
- Used by the archive smoke test in `ci/prepare-release` to validate `make install`.

## Risks
The Makefile is intentionally minimal and delegates all real behavior to the shell installer. Any drift between the usage text and `install.sh` options would confuse users.

## Test/Build Signals
`make install` succeeding inside a prepared release archive is the key validation signal.
