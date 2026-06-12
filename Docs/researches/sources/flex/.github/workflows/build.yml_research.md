# Research: sources/flex/.github/workflows/build.yml

## Purpose
This workflow defines the main CI build-and-test pipeline for flex on GitHub Actions. It covers bootstrap generation, configure, compile, test, and distribution validation on Ubuntu.

## Important APIs/data structures
- Trigger set: pushes and pull requests against `master`, excluding version tags from push handling.
- Single `build` job running on `ubuntu-22.04`.
- Steps include checkout, package installation, `./autogen.sh`, `./configure`, `make`, `make check`, and `make distcheck`.

## Control flow
- CI starts on relevant pushes or PRs.
- Installs Autotools, gettext, Bison, help2man, and documentation/compression dependencies.
- Regenerates build system files from source, configures the project, builds it, runs tests, and finally runs `distcheck` to validate distributable tarball behavior.

## Dependencies
- Depends on pinned `actions/checkout`.
- Depends on Ubuntu package availability for compiler and Autotools stack.

## Integration points
- Exercises `autogen.sh`, `configure.ac`, top-level `Makefile.am`, and downstream subdirectory rules.
- `make distcheck` validates packaging rules in addition to normal compilation.

## Risks
- Single-OS coverage can miss portability issues.
- CI depends on external apt repositories and package names remaining stable.

## Test/build signals
- `make distcheck` is a strong signal that release-packaging correctness matters, not only ordinary compilation.
- Running `autogen.sh` from source confirms the repository expects maintainers and CI to validate generated build infrastructure, not just pregenerated tarball artifacts.
