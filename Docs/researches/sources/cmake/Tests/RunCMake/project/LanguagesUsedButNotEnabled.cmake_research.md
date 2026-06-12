# Research: sources/cmake/Tests/RunCMake/project/LanguagesUsedButNotEnabled.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `add_executable()`, `set_source_files_properties()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `add_executable()` -> `set_source_files_properties()`.

## Dependencies
Directly referenced dependencies from the file content are `empty.cxx`. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `LanguagesUsedButNotEnabled-result.txt`, `LanguagesUsedButNotEnabled-stderr.txt`. The listed suite harness invokes this case via `run_cmake(LanguagesUsedButNotEnabled)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
expected output captured by `LanguagesUsedButNotEnabled-result.txt`; expected output captured by `LanguagesUsedButNotEnabled-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
