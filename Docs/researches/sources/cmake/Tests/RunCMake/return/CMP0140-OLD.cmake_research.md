# Research: sources/cmake/Tests/RunCMake/return/CMP0140-OLD.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `return` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for the `return()` command, propagation semantics, and policy `CMP0140`.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `function()`, `return()`, `endfunction()`, `func()`. Notable variables/properties: `CMP0140`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_policy()` -> `function()` -> `return()` -> `endfunction()` -> `func()`. It also defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `return` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0140-OLD-stderr.txt`. The listed suite harness invokes this case via `run_cmake(CMP0140-OLD)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `CMP0140-OLD-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
