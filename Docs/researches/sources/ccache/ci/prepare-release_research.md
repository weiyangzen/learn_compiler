# Research: sources/ccache/ci/prepare-release

## Purpose
This is the main release-assembly script. It derives a release version from GitHub refs, creates source and binary archives, and smoke-tests installed POSIX binary bundles.

## Important APIs/Data Structures
- Derived variable: `VERSION`, computed from tags, pull requests, or branch names plus commit hashes.
- Shell functions: `prepare_source_release`, `prepare_posix_binary_release`, `test_posix_binary_release`, `prepare_windows_binary_release`.
- Inputs include staged binaries in directories like `linux-x86_64-glibc-binary/` and documentation already installed under `docs/install/...`.

## Control Flow
The script computes `VERSION`, creates `release/`, archives the source tree, packages multiple POSIX and Windows binary layouts, conditionally tolerates a missing `linux-riscv64-musl-static` artifact, then installs and executes two Linux binary bundles as smoke tests before listing outputs.

## Dependencies
It depends on prior CI stages having produced named binary artifacts and installed docs/manpages. It also requires `git`, `gzip`, `xz`, `zip`, `tar`, `make`, and a working `misc/install.sh`.

## Integration Points
- Consumes outputs from `ci/build-binary`, `ci/build-darwin-binary`, and documentation install steps.
- Feeds `ci/generate-release-notes` by creating the exact release filenames that script expects.

## Risks
The artifact matrix is embedded in the script, so release engineering changes require synchronized edits. Its smoke tests only cover Linux x86_64 bundles, leaving other archives validated mainly by construction.

## Test/Build Signals
Release creation is validated by successful tar/zip generation and by `test_posix_binary_release`, which installs the bundle two different ways and runs `ccache --version -p`.
