# Research: sources/cmake/Tests/RunCMake/project/ProjectIsTopLevelSubdirectory.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `message()`, `add_subdirectory()`. Notable variables/properties: `RunCMake_TEST`, `PROJECT_IS_TOP_LEVEL`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `message()` -> `add_subdirectory()` -> `message()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `ProjectIsTopLevelSubdirectory-stdout.txt`. The listed suite harness invokes this case via `run_cmake(ProjectIsTopLevelSubdirectory)` semantics.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `ProjectIsTopLevelSubdirectory-stdout.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
