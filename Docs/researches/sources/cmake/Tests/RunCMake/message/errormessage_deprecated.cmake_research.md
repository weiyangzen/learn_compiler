# Research: sources/cmake/Tests/RunCMake/message/errormessage_deprecated.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `message` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `cmake_diagnostic()`, `message()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_diagnostic()` -> `message()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `errormessage_deprecated-result.txt`, `errormessage_deprecated-stderr.txt`. The listed suite harness invokes this case via `run_cmake(errormessage_deprecated)` semantics.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `errormessage_deprecated-result.txt`; expected output captured by `errormessage_deprecated-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
