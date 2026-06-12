# Research: sources/cmake/Tests/RunCMake/message/newline.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `message` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `execute_process()`, `foreach()`, `file()`, `message()`, `endforeach()`. Notable variables/properties: `CMAKE_COMMAND`, `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `execute_process()` -> `foreach()` -> `file()` -> `message()` -> `endforeach()`. It also iterates with `foreach()`.

## Dependencies
Directly referenced dependencies from the file content are `newline-script.cmake`, `newline-script-stdout.txt`, `newline-script-stderr.txt`. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `newline-stdout.txt`. The listed suite harness invokes this case via `run_cmake_script(newline)` semantics.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `newline-stdout.txt`; suite entry wired through `run_cmake_script` in `RunCMakeTest.cmake`.
