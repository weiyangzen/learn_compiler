# Research: sources/cmake/Tests/RunCMake/Sbom/Setup.cmake

## Purpose
Helper/verification script for the `Sbom` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`
- Notable variables/properties: `CMAKE_FIND_USE_PACKAGE_ROOT_PATH`, `OFF`, `CMAKE_FIND_USE_CMAKE_ENVIRONMENT_PATH`, `CMAKE_FIND_USE_SYSTEM_ENVIRONMENT_PATH`, `CMAKE_FIND_USE_CMAKE_SYSTEM_PATH`, `CMAKE_FIND_USE_INSTALL_PREFIX`, `CMAKE_PREFIX_PATH`, `CMAKE_CURRENT_SOURCE_DIR`

## Control Flow
- Execution is linear CMake script evaluation across 10 lines. The dominant steps are the commands `enable_language`, `set` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.

## Integration Points
- The primary integration point is the `Sbom` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 10 lines and 8 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
