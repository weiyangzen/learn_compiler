# Research: sources/cmake/Tests/RunCMake/option/CMP0077-OLD.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `option` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `option()` behavior around policy `CMP0077` and second-pass cache interactions.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `set()`, `option()`, `if()`, `message()`, `endif()`. Notable variables/properties: `CMP0077`, `TEST_VAR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_policy()` -> `set()` -> `option()` -> `if()` -> `message()` -> `endif()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `option` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0077-OLD-stderr.txt`. The listed suite harness invokes this case via `run_cmake(CMP0077-OLD)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `CMP0077-OLD-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
