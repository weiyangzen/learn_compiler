# Research: sources/ccache/cmake/CcachePackConfig.cmake

## Purpose
This file configures CPack metadata for ccache-generated binary/source packages, separate from the generated `CPackConfig.cmake`.

## Important APIs/Data Structures
- Uses `CCACHE_VERSION` to set `CPACK_PACKAGE_VERSION`.
- Chooses `CPACK_GENERATOR` as `ZIP` on Windows and `TXZ` elsewhere.
- Defines `CPACK_PACKAGE_FILE_NAME` from version, host system name, and processor.

## Control Flow
The module sets CPack variables deterministically and then includes `CPack` so packaging targets become available.

## Dependencies
It depends on `CCACHE_VERSION` having been computed earlier, typically by `CcacheVersion.cmake`, and on CPack being available in the CMake installation.

## Integration Points
- Drives the `package` target used by `ci/build-and-verify-package`.
- Influences release artifact naming for locally generated CPack outputs.

## Risks
Because naming is based on the host rather than an explicit target triple, cross-build packaging may produce unexpected filenames. The module is intentionally small, so any packaging nuance must be implemented elsewhere.

## Test/Build Signals
Successful `package` target generation and the expected archive filename format are the practical signals.
