# Research: sources/cmake/Tests/RunCMake/set_property/FILE_SET-PROPERTY-missing.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `set_property` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `add_library()`, `target_sources()`, `set_property()`. Notable variables/properties: `FILE_SET`, `TARGET`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `add_library()` -> `target_sources()` -> `set_property()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `FILE_SET-PROPERTY-missing-result.txt`, `FILE_SET-PROPERTY-missing-stderr.txt`. The listed suite harness invokes this case via `run_cmake(FILE_SET-PROPERTY-missing)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `FILE_SET-PROPERTY-missing-result.txt`; expected output captured by `FILE_SET-PROPERTY-missing-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
