# Research: sources/cmake/Tests/RunCMake/PositionIndependentCode/CMP0083-cmp0083_new-check.cmake

## Purpose
Helper/verification script for the `PositionIndependentCode` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `include`, `check_executable`, `if`, `set`, `endif`, `elseif`, `else`
- Notable variables/properties: `STREQUAL`, `PIE`, `NOT`, `NO_PIE`, `CMP0083`, `NEW`, `MATCHES`

## Control Flow
- Execution is linear CMake script evaluation across 22 lines. The dominant steps are the commands `include`, `check_executable`, `if`, `set`, `endif`, `elseif` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${RunCMake_TEST_BINARY_DIR}/${RunCMake_TEST_CONFIG}/CMP0083_config.cmake`
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`

## Integration Points
- The primary integration point is the `PositionIndependentCode` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 22 lines and 18 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`
