# Research: sources/cmake/Tests/CMakeTests/CheckCMakeTest.cmake

## Purpose
This CMake script is a focused fixture used by a higher-level test harness. Its purpose is to exercise one command path or validate one narrow behavior with explicit expected results.

## Important APIs/Data Structures
Locally defined helpers: `check_cmake_test_single`, `check_cmake_test`. Primary CMake commands exercised: `get_filename_component`, `function`, `message`, `execute_process`, `string`, `if`, `endif`, `endfunction`, `foreach`, `check_cmake_test_single`.

## Control Flow
The script is driven by function=2, foreach=1, if=2, execute_process=1. The file alternates between local variable setup and subprocess execution, then validates the returned status/output before continuing.

## Dependencies
Direct dependencies include `the current CMake executable and its script/configure modes`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. It depends on subprocess behavior, which makes it sensitive to host tools, environment variables, and platform-specific command output.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Subprocess return codes and captured stdout/stderr are part of the observable test signal. Compile-probe result variables are treated as the build signal under test.
