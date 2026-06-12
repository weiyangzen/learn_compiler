# Research: sources/cmake/Tests/RunCMake/RunCTest.cmake

## Purpose
Shared CTest-oriented harness wrapper that centralizes test-driver execution patterns for RunCMake cases that validate `ctest` behavior.

## Important APIs/Data Structures
- Key CMake commands: `include`, `unset`, `function`, `configure_file`, `if`, `else`, `file`, `endif`, `set`, `run_cmake_command`, `endfunction`
- Notable variables/properties: `OSI`, `BSD`, `LICENSE`, `ENV`, `CTEST_PARALLEL_LEVEL`, `CTEST_OUTPUT_ON_FAILURE`, `CTEST_NO_TESTS_ACTION`, `CASE_NAME`, `ONLY`, `EXISTS`, `REMOVE`, `NOT`

## Control Flow
- Execution is linear CMake script evaluation across 33 lines. The dominant steps are the commands `include`, `unset`, `function`, `configure_file`, `if`, `else` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`

## Integration Points
- The primary integration point is the `RunCTest.cmake` suite runner and the shared `RunCMake.cmake` harness semantics.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 33 lines and 30 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
