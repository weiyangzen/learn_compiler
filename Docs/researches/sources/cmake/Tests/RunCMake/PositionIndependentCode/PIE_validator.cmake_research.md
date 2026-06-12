# Research: sources/cmake/Tests/RunCMake/PositionIndependentCode/PIE_validator.cmake

## Purpose
Helper/verification script for the `PositionIndependentCode` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `include_guard`, `function`, `set`, `if`, `else`, `endif`, `execute_process`, `elseif`, `message`, `endfunction`
- Notable variables/properties: `GLOBAL`, `CHECK_EXECUTABLE`, `UNKNOWN`, `PARENT_SCOPE`, `CMAKE_SYSTEM_NAME`, `STREQUAL`, `CMAKE_COMMAND`, `LANG`, `LC_ALL`, `COMMAND`, `OUTPUT_VARIABLE`, `ERROR_VARIABLE`

## Control Flow
- Execution is linear CMake script evaluation across 32 lines. The dominant steps are the commands `include_guard`, `function`, `set`, `if`, `else`, `endif` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`

## Integration Points
- The primary integration point is the `PositionIndependentCode` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 32 lines and 27 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`
