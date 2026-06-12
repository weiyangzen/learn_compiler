# Research: sources/cmake/Tests/RunCMake/RuntimePath/Relative.cmake

## Purpose
Case-specific CMake script for the `RuntimePath` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `if`, `endif`, `message`, `else`, `return`, `function`, `add_custom_command`, `endfunction`, `get_filename_component`, `add_library`
- Notable variables/properties: `NOT`, `CMAKE_SHARED_LIBRARY_RPATH_ORIGIN_TOKEN`, `CMAKE_C_PLATFORM_ID`, `STREQUAL`, `ORIGIN`, `FATAL_ERROR`, `RPATH`, `STATUS`, `CMAKE_BUILD_RPATH_USE_ORIGIN`, `TARGET`, `POST_BUILD`, `COMMAND`

## Control Flow
- Execution is linear CMake script evaluation across 76 lines. The dominant steps are the commands `enable_language`, `set`, `if`, `endif`, `message`, `else` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `RelativeCheck.cmake`

## Integration Points
- The primary integration point is the `RuntimePath` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 76 lines and 65 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `RelativeCheck.cmake`
