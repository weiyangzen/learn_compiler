# Research: sources/cmake/Tests/RunCMake/Swift/EmitModuleSeparately.cmake

## Purpose
Case-specific CMake script for the `Swift` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `cmake_policy`, `if`, `message`, `endif`, `enable_language`, `add_library`, `target_link_libraries`
- Notable variables/properties: `SET`, `CMP0157`, `NEW`, `CMP0215`, `NOT`, `CMAKE_GENERATOR`, `MATCHES`, `SEND_ERROR`, `STATIC`, `PRIVATE`

## Control Flow
- Execution is linear CMake script evaluation across 12 lines. The dominant steps are the commands `cmake_policy`, `if`, `message`, `endif`, `enable_language`, `add_library` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `EmitModuleSeparately-build-check.cmake`, `EmitModuleSeparatelyDirectoryStyle-build-check.cmake`, `EmitModuleSeparatelyDirectoryStyle.cmake`, `EmitModuleSeparatelyExistingModulePath-build-check.cmake`

## Integration Points
- The primary integration point is the `Swift` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 12 lines and 9 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `EmitModuleSeparately-build-check.cmake`, `EmitModuleSeparatelyDirectoryStyle-build-check.cmake`, `EmitModuleSeparatelyDirectoryStyle.cmake`, `EmitModuleSeparatelyExistingModulePath-build-check.cmake`
