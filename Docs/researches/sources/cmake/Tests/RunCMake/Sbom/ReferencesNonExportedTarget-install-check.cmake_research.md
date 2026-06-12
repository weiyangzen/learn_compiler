# Research: sources/cmake/Tests/RunCMake/Sbom/ReferencesNonExportedTarget-install-check.cmake

## Purpose
Helper/verification script for the `Sbom` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set`, `expect_value`, `string`, `expect_object`
- Notable variables/properties: `CMAKE_CURRENT_LIST_DIR`, `CREATION_INFO_EXPECTED`, `SBOM`, `SPDX_DOCUMENT_EXPECTED`, `APPLICATION_EXPECTED`, `DEPENDENCY_EXPECTED`, `BUILD_LINKED_LIBRARIES_EXPECTED`, `JSON`, `CREATION_INFO`, `GET`, `SPDX_DOCUMENT`, `LINKED_LIBRARIES`

## Control Flow
- Execution is linear CMake script evaluation across 72 lines. The dominant steps are the commands `include`, `set`, `expect_value`, `string`, `expect_object` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`

## Integration Points
- The primary integration point is the `Sbom` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 72 lines and 64 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
