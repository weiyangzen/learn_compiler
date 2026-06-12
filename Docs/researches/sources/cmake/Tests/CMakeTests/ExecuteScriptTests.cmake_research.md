# Research: sources/cmake/Tests/CMakeTests/ExecuteScriptTests.cmake

## Purpose
This script is part of a script-mode regression harness. It defines individual pass/fail cases or the logic that enumerates and executes those cases.

## Important APIs/Data Structures
Locally defined helpers: `execute_one_script_test`, `execute_all_script_tests`. Primary CMake commands exercised: `function`, `message`, `execute_process`, `if`, `endif`, `else`, `endfunction`, `file`, `string`, `set`. Important variables/data holders include `count`, `regex`, `testname`, `expected_result`. The harness treats `testname` and expected result tags in comments as the main data model for enumerated script-mode cases.

## Control Flow
The script is driven by function=2, foreach=1, if=4, execute_process=1. The file alternates between local variable setup and subprocess execution, then validates the returned status/output before continuing.

## Dependencies
Direct dependencies include `the current CMake executable and its script/configure modes`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. It depends on subprocess behavior, which makes it sensitive to host tools, environment variables, and platform-specific command output.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Subprocess return codes and captured stdout/stderr are part of the observable test signal.
