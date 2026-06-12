# Research: sources/cmake/Tests/RunCMake/message/warnmessage-rootdir.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `message` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `message()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `message()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `warnmessage-rootdir-stderr.txt`. The listed suite harness invokes this case via `run_cmake_command(warnmessage-rootdir)` semantics. Textual references from other listed files include `RunCMakeTest.cmake`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `warnmessage-rootdir-stderr.txt`; suite entry wired through `run_cmake_command` in `RunCMakeTest.cmake`.
