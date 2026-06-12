# Research: sources/distcc/.github/workflows/c-build.yml

## Purpose
This workflow is the main cross-platform C build check for distcc. It bootstraps the build system, configures the project, compiles it, and runs `make check` on macOS and Ubuntu.

## Important APIs/Data Structures
- Triggers on all pushes and pull requests.
- Matrix job `make_check` spans `macOS-latest` and `ubuntu-latest`.
- Uses `ConorMacBride/install-package@v1` to install autoconf/automake/popt/Python and platform-specific dev packages.
- Build steps run `./autogen.sh`, `./configure`, `make`, and `make check`.

## Control Flow
GitHub starts one job per OS. Each job checks out the repo, installs dependencies, resolves a usable Python interpreter with `which python3.13 || which python3`, regenerates `configure`, configures distcc with that interpreter, then builds and runs the test suite.

## Dependencies
- GitHub Actions hosted runners.
- Homebrew or apt packages listed in the workflow.
- Repository scripts `autogen.sh` and generated `configure`.

## Integration Points
- Exercises the Autoconf bootstrap path and the `Makefile.in` test targets.
- The Python pin comment shows explicit coordination with include-server Python compatibility on macOS.

## Risks
- Hosted runner toolchain drift can break reproducibility.
- The comment about macOS Python 3.14 indicates a known unstable edge in interpreter compatibility.
- This workflow does not cover optional configure combinations such as disabled features or auth modes.

## Test/Build Signals
This is a direct build signal. Success means bootstrap, configure, compile, and `make check` all work on the two primary CI platforms.
