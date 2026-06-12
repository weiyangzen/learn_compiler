# Research: sources/cmake/Tests/RunCMake/project/CMP0096-OLD.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `include()`. Notable variables/properties: `CMP0096`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_policy()` -> `include()`.

## Dependencies
Directly referenced dependencies from the file content are `CMP0096-common.cmake`. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0096-OLD-stderr.txt`, `CMP0096-OLD-stdout.txt`. The listed suite harness invokes this case via `run_cmake(CMP0096-OLD)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `CMP0096-OLD-stderr.txt`; expected output captured by `CMP0096-OLD-stdout.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
