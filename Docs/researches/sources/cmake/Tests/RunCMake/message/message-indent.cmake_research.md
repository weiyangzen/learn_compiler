# Research: sources/cmake/Tests/RunCMake/message/message-indent.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `message` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `function()`, `message()`, `list()`, `foreach()`, `if()`, `debug_list()`, `else()`, `endif()`. Notable variables/properties: `CMAKE_MESSAGE_INDENT`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `function()` -> `message()` -> `list()` -> `foreach()` -> `list()` -> `if()` -> `debug_list()` -> `else()`. It also contains conditional branches via `if()`, iterates with `foreach()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `message-indent-stdout.txt`. The listed suite harness invokes this case via `run_cmake_command(message-indent)` semantics. Textual references from other listed files include `RunCMakeTest.cmake`.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `message-indent-stdout.txt`; suite entry wired through `run_cmake_command` in `RunCMakeTest.cmake`.
