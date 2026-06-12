# Research: sources/cmake/Tests/RunCMake/project/ProjectTwice.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `project()`, `foreach()`, `if()`, `message()`, `endif()`, `endforeach()`. Notable variables/properties: `PROJECT_VERSION`, `PROJECT_VERSION_MAJOR`, `PROJECT_VERSION_MINOR`, `PROJECT_VERSION_PATCH`, `PROJECT_VERSION_TWEAK`, `PROJECT_DESCRIPTION`, `PROJECT_HOMEPAGE_URL`, `CMAKE_`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `project()` -> `foreach()` -> `if()` -> `message()` -> `endif()` -> `if()` -> `message()` -> `endif()`. It also contains conditional branches via `if()`, iterates with `foreach()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
The listed suite harness invokes this case via `run_cmake(ProjectTwice)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
