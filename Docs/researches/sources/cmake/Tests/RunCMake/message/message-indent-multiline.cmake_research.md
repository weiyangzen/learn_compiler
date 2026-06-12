# Research: sources/cmake/Tests/RunCMake/message/message-indent-multiline.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `message` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `list()`, `set()`, `message()`. Notable variables/properties: `CMAKE_MESSAGE_INDENT`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `list()` -> `set()` -> `message()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `message-indent-multiline-stderr.txt`, `message-indent-multiline-stdout.txt`. The listed suite harness invokes this case via `run_cmake_command(message-indent-multiline)` semantics. Textual references from other listed files include `RunCMakeTest.cmake`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `message-indent-multiline-stderr.txt`; expected output captured by `message-indent-multiline-stdout.txt`; suite entry wired through `run_cmake_command` in `RunCMakeTest.cmake`.
