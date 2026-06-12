# Research: sources/cmake/Tests/RunCMake/Syntax/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `Syntax` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake`, `if`, `endif`, `function`, `string`, `set`, `run_cmake_command`, `endfunction`, `run_override`
- Notable variables/properties: `BOM`, `UTF`, `NOT`, `TOLOWER`, `CMAKE_COMMAND`, `DFUNCTION_NAME`

## Control Flow
- Execution is linear CMake script evaluation across 137 lines. The dominant steps are the commands `include`, `run_cmake`, `if`, `endif`, `function`, `string` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`, `${RunCMake_SOURCE_DIR}/EscapeCharsDisallowed.cmake`
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- The primary integration point is the `Syntax` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 137 lines and 130 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `CMakeLists.txt`
