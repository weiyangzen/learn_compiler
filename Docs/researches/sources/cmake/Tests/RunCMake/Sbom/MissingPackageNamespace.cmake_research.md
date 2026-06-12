# Research: sources/cmake/Tests/RunCMake/Sbom/MissingPackageNamespace.cmake

## Purpose
Case-specific CMake script for the `Sbom` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `include`, `add_executable`, `find_package`, `target_link_libraries`, `install`
- Notable variables/properties: `CMAKE_CURRENT_LIST_DIR`, `REQUIRED`, `NO_DEFAULT_PATH`, `PATHS`, `PUBLIC`, `TARGETS`, `EXPORT`, `DESTINATION`

## Control Flow
- Execution is linear CMake script evaluation across 22 lines. The dominant steps are the commands `include`, `add_executable`, `find_package`, `target_link_libraries`, `install` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${CMAKE_CURRENT_LIST_DIR}/Setup.cmake`, `CMakePackageConfigHelpers`, `GNUInstallDirs`
- Listed sibling integration files: `MissingPackageNamespace-install-check.cmake`

## Integration Points
- The primary integration point is the `Sbom` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 22 lines and 17 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `MissingPackageNamespace-install-check.cmake`
