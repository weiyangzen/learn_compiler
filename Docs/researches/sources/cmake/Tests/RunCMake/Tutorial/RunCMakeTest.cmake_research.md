# Research: sources/cmake/Tests/RunCMake/Tutorial/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `Tutorial` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake`, `function`, `if`, `set`, `else`, `endif`, `list`, `unset`, `run_cmake_command`, `return`, `endfunction`
- Notable variables/properties: `ARGV1`, `STREQUAL`, `TUTORIALPROJECT_SUBDIR`, `APPEND`, `DCMAKE_BUILD_TYPE`, `NO_PRESET`, `DCMAKE_CXX_STANDARD`, `ARGV2`, `SETUP_CMAKE_PREFIX`, `DCMAKE_PREFIX_PATH`, `CMAKE_COMMAND`, `NOT`

## Control Flow
- Execution is linear CMake script evaluation across 88 lines. The dominant steps are the commands `include`, `run_cmake`, `function`, `if`, `set`, `else` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`, `${RunCMake_BINARY_DIR}/Inspect-build/info.cmake`
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- The primary integration point is the `Tutorial` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 88 lines and 67 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `CMakeLists.txt`
