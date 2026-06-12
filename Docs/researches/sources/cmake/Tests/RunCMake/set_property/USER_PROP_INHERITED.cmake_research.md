# Research: sources/cmake/Tests/RunCMake/set_property/USER_PROP_INHERITED.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `set_property` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `foreach()`, `define_property()`, `endforeach()`, `get_property()`, `message()`, `set_property()`, `add_subdirectory()`. Notable variables/properties: `TARGET`, `TEST`, `USER_PROP`, `USER_PROP1`, `USER_PROP2`, `USER_PROP3`, `USER_PROP4`, `USER_PROP_INHERITED`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `foreach()` -> `define_property()` -> `endforeach()` -> `get_property()` -> `message()` -> `set_property()` -> `get_property()`. It also iterates with `foreach()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `USER_PROP_INHERITED-stdout.txt`. The listed suite harness invokes this case via `run_cmake(USER_PROP_INHERITED)` semantics.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `USER_PROP_INHERITED-stdout.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
