# Research: sources/ccache/ci/build-darwin-binary

## Purpose
This script builds a macOS universal binary by compiling separate `x86_64` and `arm64` release binaries and merging them with `lipo`.

## Important APIs/Data Structures
- Internal shell function: `build(arch)`.
- Key CMake defines: `CMAKE_OSX_DEPLOYMENT_TARGET=10.15`, `CMAKE_OSX_ARCHITECTURES`, `CMAKE_SYSTEM_PROCESSOR`, `DEPS=DOWNLOAD`, `ENABLE_TESTING=OFF`.
- External tools: `cmake`, `lipo`, `find`.

## Control Flow
For each architecture in `x86_64 arm64`, the script configures and builds a separate tree, accumulates the produced `ccache` paths, then creates `install/ccache` with `lipo -create` and prints architecture info plus a file listing.

## Dependencies
It depends on Apple toolchain support for both target architectures and on `lipo` being available in the build environment.

## Integration Points
- Produces the `darwin-binary/ccache` artifact later consumed by `ci/prepare-release`.
- Exercises CMake logic that tolerates per-arch build directories and downloaded dependencies.

## Risks
Any mismatch in deployment target or per-arch dependency availability can make the merge fail late. Tests are disabled, so correctness is inferred from successful linking and `lipo -info`.

## Test/Build Signals
Successful per-arch builds and a valid universal binary reported by `lipo -info` are the intended signals.
