# Research: sources/cmake/Tests/RunCMake/set_property/FILE_SET.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `set_property` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `add_library()`, `target_sources()`, `set_property()`, `get_property()`, `if()`, `message()`, `endif()`. Notable variables/properties: `FILE_SET`, `TARGET`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `add_library()` -> `target_sources()` -> `set_property()` -> `get_property()` -> `if()` -> `message()` -> `endif()` -> `set_property()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
The listed suite harness invokes this case via `run_cmake(FILE_SET)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
