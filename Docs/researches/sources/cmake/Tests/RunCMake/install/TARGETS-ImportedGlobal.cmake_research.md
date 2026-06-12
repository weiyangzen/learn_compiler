# Research: sources/cmake/Tests/RunCMake/install/TARGETS-ImportedGlobal.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `add_library()`, `set_property()`, `install()`. Notable variables/properties: `TARGET`, `TARGETS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `add_library()` -> `set_property()` -> `install()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-ImportedGlobal-result.txt`, `TARGETS-ImportedGlobal-stderr.txt`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences.

## Test/Build Signals
## Test/build signals
expected output captured by `TARGETS-ImportedGlobal-result.txt`; expected output captured by `TARGETS-ImportedGlobal-stderr.txt`.
