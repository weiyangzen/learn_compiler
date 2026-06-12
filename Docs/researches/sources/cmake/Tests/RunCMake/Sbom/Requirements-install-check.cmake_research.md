# Research: sources/cmake/Tests/RunCMake/Sbom/Requirements-install-check.cmake

## Purpose
Helper/verification script for the `Sbom` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `include`, `set`, `expect_value`, `string`, `expect_object`
- Notable variables/properties: `CMAKE_CURRENT_LIST_DIR`, `CREATION_INFO`, `SBOM`, `BAR_SPDX_DOCUMENT`, `FOO_SPDX_DOCUMENT`, `FOO_LIBB`, `BAR_LIBB`, `BAR_LIBC`, `BAR_LIBD`, `BAR_DEPENDENCY_TEST`, `BAR_DEPENDENCY_FOO`, `CREATION_INFO_EXPECTED`

## Control Flow
- Execution is linear CMake script evaluation across 149 lines. The dominant steps are the commands `include`, `set`, `expect_value`, `string`, `expect_object` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`

## Integration Points
- The primary integration point is the `Sbom` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 149 lines and 134 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
