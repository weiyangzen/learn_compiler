# Research: sources/cmake/Tests/RunCMake/message/message-context.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `message` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `function()`, `list()`, `message()`, `endfunction()`, `bar()`, `baz()`, `foo()`. Notable variables/properties: `CMAKE_MESSAGE_CONTEXT`, `CMAKE_MESSAGE_INDENT`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `function()` -> `list()` -> `message()` -> `endfunction()` -> `function()` -> `list()` -> `message()` -> `endfunction()`. It also defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `RunCMakeTest.cmake`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
