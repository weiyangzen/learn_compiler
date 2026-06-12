# Research: sources/cmake/Tests/RunCMake/ScriptMode/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `ScriptMode` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake_command`
- Notable variables/properties: `CMAKE_COMMAND`

## Control Flow
- Execution is linear CMake script evaluation across 3 lines. The dominant steps are the commands `include`, `run_cmake_command` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`

## Integration Points
- The primary integration point is the `ScriptMode` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 3 lines and 2 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
