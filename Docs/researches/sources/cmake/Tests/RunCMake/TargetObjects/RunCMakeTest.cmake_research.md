# Research: sources/cmake/Tests/RunCMake/TargetObjects/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `TargetObjects` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake`, `if`, `endif`, `function`, `set`, `run_cmake_command`, `endfunction`, `run_cmake_and_build`
- Notable variables/properties: `STREQUAL`, `AND`, `ENV`, `CMAKE_OSX_ARCHITECTURES`, `MATCHES`, `CMAKE_COMMAND`

## Control Flow
- Execution is linear CMake script evaluation across 16 lines. The dominant steps are the commands `include`, `run_cmake`, `if`, `endif`, `function`, `set` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- The primary integration point is the `TargetObjects` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 16 lines and 13 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `CMakeLists.txt`
