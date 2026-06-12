# Research: sources/cmake/Tests/RunCMake/set_tests_properties/DIRECTORY-invalid.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `set_tests_properties` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `set_tests_properties()` directory scoping and invalid-directory diagnostics.

## Important APIs/Data Structures
Primary commands: `enable_testing()`, `set_tests_properties()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_testing()` -> `set_tests_properties()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `set_tests_properties` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `DIRECTORY-invalid-result.txt`, `DIRECTORY-invalid-stderr.txt`.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `DIRECTORY-invalid-result.txt`; expected output captured by `DIRECTORY-invalid-stderr.txt`.
