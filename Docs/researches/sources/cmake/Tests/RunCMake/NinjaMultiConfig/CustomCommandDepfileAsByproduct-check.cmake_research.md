# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandDepfileAsByproduct-check.cmake

## Purpose
This file is a post-configure or post-build assertion script for the `CustomCommandDepfileAsByproduct` case. It inspects generated Ninja/CMake artifacts, accumulates failures in `RunCMake_TEST_FAILED`, and turns a modeled generator behavior into an explicit pass/fail check. The script is 47 lines.

## Important APIs/Data Structures
- Defined helpers: function `_run_ninja`.
- Dominant CMake commands: `set`, `file`, `if`, `string`, `list`, `endif`, `function`, `execute_process`, `message`, `endfunction`.
- Important state variables: `log`, `RunCMake_TEST_FAILED`, `ninja_stdout`.

## Control Flow
The script executes as an assertion pass after the case has already configured or built. Its observable flow is `set` -> `file` -> `if` -> `string` -> `list` -> `endif` -> `function` -> `execute_process`, usually reading generated files, matching expected strings or regexes, optionally invoking Ninja directly, and appending descriptive text to `RunCMake_TEST_FAILED` before returning control to the harness.

## Dependencies
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandDepfileAsByproduct.cmake`.

## Risks
- Checks often match exact build-file fragments or command output, so they can become brittle when Ninja/CMake rewrites formatting without changing semantics.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandDepfileAsByproduct.cmake`.
