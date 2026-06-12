# Research: sources/cmake/Tests/RunCMake/project/LanguagesDuplicate.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `project()`, `get_property()`, `foreach()`, `if()`, `message()`, `endif()`, `endforeach()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `project()` -> `get_property()` -> `foreach()` -> `if()` -> `message()` -> `endif()` -> `endforeach()`. It also contains conditional branches via `if()`, iterates with `foreach()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `LanguagesDuplicate-check.cmake`. The listed suite harness invokes this case via `run_cmake(LanguagesDuplicate)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
post-action verification in `LanguagesDuplicate-check.cmake`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
