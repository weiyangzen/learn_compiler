# Research: sources/cmake/Tests/RunCMake/return/CMP0140-NEW.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `return` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for the `return()` command, propagation semantics, and policy `CMP0140`.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `function()`, `set()`, `return()`, `endfunction()`, `func()`, `if()`, `message()`. Notable variables/properties: `CMP0140`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_policy()` -> `function()` -> `set()` -> `return()` -> `endfunction()` -> `set()` -> `func()` -> `if()`. It also contains conditional branches via `if()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `return` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
The listed suite harness invokes this case via `run_cmake(CMP0140-NEW)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
