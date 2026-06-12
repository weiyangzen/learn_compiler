# Research: sources/ccache/ci/build-docs

## Purpose
This is a minimal documentation build driver. It configures a build tree and invokes the documentation install target into a local staging directory.

## Important APIs/Data Structures
- Fixed build directory variable: `dir=build`.
- External tools: `cmake`, `ninja`.
- It relies on the `doc/install` target existing in the configured build graph.

## Control Flow
The script runs `cmake -B build`, then calls `ninja -C build doc/install` with `DESTDIR=$(pwd)/install`.

## Dependencies
It assumes the chosen generator is Ninja-compatible and that the documentation target is configured by the top-level CMake build.

## Integration Points
- Documentation output is later consumed by release preparation scripts such as `ci/prepare-release`.
- It validates install-directory generation from the `cmake/` configuration layer.

## Risks
Because configuration flags are implicit, environment changes that alter the default generator or doc tool availability can break the script. It also does not verify the contents of the staged docs beyond target success.

## Test/Build Signals
Successful configure and `doc/install` target execution are the only built-in signals.
