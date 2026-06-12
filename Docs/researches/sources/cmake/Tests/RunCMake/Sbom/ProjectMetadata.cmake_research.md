# Research: sources/cmake/Tests/RunCMake/Sbom/ProjectMetadata.cmake

## Purpose
Case-specific CMake script for the `Sbom` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `include`, `project`, `add_library`, `install`
- Notable variables/properties: `CMAKE_CURRENT_LIST_DIR`, `LANGUAGES`, `DESCRIPTION`, `SPDX_LICENSE`, `BSD`, `HOMEPAGE_URL`, `VERSION`, `INTERFACE`, `TARGETS`, `EXPORT`, `DESTINATION`

## Control Flow
- Execution is linear CMake script evaluation across 18 lines. The dominant steps are the commands `include`, `project`, `add_library`, `install` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${CMAKE_CURRENT_LIST_DIR}/Setup.cmake`, `CMakePackageConfigHelpers`, `GNUInstallDirs`
- Listed sibling integration files: `ProjectMetadata-install-check.cmake`

## Integration Points
- The primary integration point is the `Sbom` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 18 lines and 14 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `ProjectMetadata-install-check.cmake`
