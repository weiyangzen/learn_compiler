# Research: sources/cmake/Tests/RunCMake/option/CMP0077-WARN.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `option` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `option()` behavior around policy `CMP0077` and second-pass cache interactions.

## Important APIs/Data Structures
Primary commands: `set()`, `option()`. Notable variables/properties: `TEST_VAR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `set()` -> `option()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `option` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0077-WARN-stderr.txt`. The listed suite harness invokes this case via `run_cmake(CMP0077-WARN)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `CMP0077-WARN-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
