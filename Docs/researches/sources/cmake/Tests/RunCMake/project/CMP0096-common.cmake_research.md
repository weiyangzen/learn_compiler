# Research: sources/cmake/Tests/RunCMake/project/CMP0096-common.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `project` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `include()`, `project()`, `print_versions()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `project()` -> `print_versions()` -> `project()` -> `print_versions()`.

## Dependencies
Directly referenced dependencies from the file content are `PrintVersions.cmake`. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `CMP0096-NEW.cmake`, `CMP0096-OLD.cmake`, `CMP0096-WARN.cmake`.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
