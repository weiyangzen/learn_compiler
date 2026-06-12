# Research: sources/cmake/Tests/RunCMake/install/TARGETS-OUTPUT_NAME.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `set()`, `add_executable()`, `set_property()`, `add_library()`, `install()`. Notable variables/properties: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `TARGET`, `TARGETS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `set()` -> `add_executable()` -> `set_property()` -> `add_executable()` -> `set_property()` -> `add_executable()` -> `set_property()`.

## Dependencies
Directly referenced dependencies from the file content are `main.c`, `obj1.c`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-OUTPUT_NAME-all-check.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-OUTPUT_NAME-all-check.cmake`.
