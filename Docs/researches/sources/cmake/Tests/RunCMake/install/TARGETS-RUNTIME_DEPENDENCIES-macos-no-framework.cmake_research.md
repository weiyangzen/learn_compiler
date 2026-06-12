# Research: sources/cmake/Tests/RunCMake/install/TARGETS-RUNTIME_DEPENDENCIES-macos-no-framework.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_executable()`, `install()`. Notable variables/properties: `TARGETS`, `RUNTIME_DEPENDENCIES`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `add_executable()` -> `install()`.

## Dependencies
Directly referenced dependencies from the file content are `main.c`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-RUNTIME_DEPENDENCIES-macos-no-framework-result.txt`, `TARGETS-RUNTIME_DEPENDENCIES-macos-no-framework-stderr.txt`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences.

## Test/Build Signals
## Test/build signals
expected output captured by `TARGETS-RUNTIME_DEPENDENCIES-macos-no-framework-result.txt`; expected output captured by `TARGETS-RUNTIME_DEPENDENCIES-macos-no-framework-stderr.txt`.
