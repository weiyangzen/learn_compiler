# Research: sources/cmake/Tests/RunCMake/project/CMP0048-NEW.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `include()`, `project()`, `print_versions()`, `set()`. Notable variables/properties: `PROJECT_VERSION`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `project()` -> `print_versions()` -> `project()` -> `print_versions()` -> `set()` -> `project()` -> `print_versions()`.

## Dependencies
Directly referenced dependencies from the file content are `PrintVersions.cmake`. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `CMP0048-NEW-stdout.txt`. The listed suite harness invokes this case via `run_cmake(CMP0048-NEW)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `CMP0048-NEW-stdout.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
