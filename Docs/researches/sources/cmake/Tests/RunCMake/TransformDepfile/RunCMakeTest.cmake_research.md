# Research: sources/cmake/Tests/RunCMake/TransformDepfile/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `TransformDepfile` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `function`, `set`, `run_cmake_command`, `endfunction`, `if`, `run_transform_depfile`, `else`, `endif`
- Notable variables/properties: `CMAKE_COMMAND`, `CMAKE_CURRENT_LIST_DIR`, `WIN32`

## Control Flow
- Execution is linear CMake script evaluation across 17 lines. The dominant steps are the commands `include`, `function`, `set`, `run_cmake_command`, `endfunction`, `if` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`

## Integration Points
- The primary integration point is the `TransformDepfile` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 17 lines and 15 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
