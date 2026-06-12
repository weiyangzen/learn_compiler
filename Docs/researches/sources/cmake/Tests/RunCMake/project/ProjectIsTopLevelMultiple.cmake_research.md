# Research: sources/cmake/Tests/RunCMake/project/ProjectIsTopLevelMultiple.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `project()`, `if()`, `message()`, `endif()`. Notable variables/properties: `RunCMake_TEST`, `PROJECT_IS_TOP_LEVEL`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `project()` -> `if()` -> `message()` -> `endif()` -> `if()` -> `message()` -> `endif()` -> `if()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `ProjectIsTopLevelMultiple-stdout.txt`. The listed suite harness invokes this case via `run_cmake(ProjectIsTopLevelMultiple)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `ProjectIsTopLevelMultiple-stdout.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
