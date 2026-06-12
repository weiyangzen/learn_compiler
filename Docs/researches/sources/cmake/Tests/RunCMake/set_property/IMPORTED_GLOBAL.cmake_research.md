# Research: sources/cmake/Tests/RunCMake/set_property/IMPORTED_GLOBAL.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `set_property` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `macro()`, `get_property()`, `message()`, `endmacro()`, `add_library()`, `print_property()`, `set_property()`, `add_subdirectory()`. Notable variables/properties: `TARGET`, `IMPORTED_GLOBAL`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `macro()` -> `get_property()` -> `message()` -> `endmacro()` -> `add_library()` -> `print_property()` -> `set_property()` -> `print_property()`. It also defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are `test.cpp`. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `IMPORTED_GLOBAL-result.txt`, `IMPORTED_GLOBAL-stderr.txt`, `IMPORTED_GLOBAL-stdout.txt`. The listed suite harness invokes this case via `run_cmake(IMPORTED_GLOBAL)` semantics.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `IMPORTED_GLOBAL-result.txt`; expected output captured by `IMPORTED_GLOBAL-stderr.txt`; expected output captured by `IMPORTED_GLOBAL-stdout.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
