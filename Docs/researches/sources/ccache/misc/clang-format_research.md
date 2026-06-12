# Research: sources/ccache/misc/clang-format

## Purpose
This wrapper locates or bootstraps a pinned `clang-format` binary so formatting commands can run with a stable version across platforms.

## Important APIs/Data Structures
- Environment override: `CLANG_FORMAT`.
- Cached executable path: `misc/.clang-format-exe`.
- Pinned metadata: `clang_format_version=18`, release tag, per-platform URL suffixes, and SHA-256 checksums.

## Control Flow
The script first honors `CLANG_FORMAT`, otherwise checks for a cached local executable. If absent, it identifies the platform, downloads the correct static binary with `wget` or `curl`, optionally verifies the checksum with `sha256sum`, marks it executable, stores it in place, and finally `exec`s it with the user’s arguments.

## Dependencies
It depends on network access for the bootstrap path and on either `wget` or `curl`. Integrity verification also depends on `sha256sum`.

## Integration Points
- Used by `misc/format-files`.
- Lets developer tooling avoid depending on a system `clang-format` package version.

## Risks
If `sha256sum` is missing, the wrapper continues without integrity verification. The downloaded binary source is an external GitHub release, so availability and trust are external concerns.

## Test/Build Signals
Running `--version` through this wrapper or successfully formatting a file confirms the resolution path works.
