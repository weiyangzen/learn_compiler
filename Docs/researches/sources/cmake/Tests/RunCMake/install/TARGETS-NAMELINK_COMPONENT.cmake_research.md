# Research: sources/cmake/Tests/RunCMake/install/TARGETS-NAMELINK_COMPONENT.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `set()`, `macro()`, `add_library()`, `set_target_properties()`, `endmacro()`, `add_versioned_library()`, `install()`. Notable variables/properties: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `TARGETS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `set()` -> `macro()` -> `add_library()` -> `set_target_properties()` -> `endmacro()` -> `add_versioned_library()` -> `add_library()`. It also defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are `obj1.c`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-NAMELINK_COMPONENT-all-check.cmake`, `TARGETS-NAMELINK_COMPONENT-dev-check.cmake`, `TARGETS-NAMELINK_COMPONENT-lib-check.cmake`, `TARGETS-NAMELINK_COMPONENT-uns-check.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-NAMELINK_COMPONENT-all-check.cmake`, `TARGETS-NAMELINK_COMPONENT-dev-check.cmake`, `TARGETS-NAMELINK_COMPONENT-lib-check.cmake`.
