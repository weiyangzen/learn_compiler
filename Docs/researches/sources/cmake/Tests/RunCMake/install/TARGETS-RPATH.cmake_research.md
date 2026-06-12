# Research: sources/cmake/Tests/RunCMake/install/TARGETS-RPATH.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `cmake_policy()`, `enable_language()`, `set()`, `add_library()`, `add_executable()`, `target_link_libraries()`, `set_property()`, `set_target_properties()`. Notable variables/properties: `CMP0068`, `CMAKE_BUILD_WITH_INSTALL_RPATH`, `TARGET`, `CMAKE_CURRENT_BINARY_DIR`, `TARGETS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_policy()` -> `enable_language()` -> `set()` -> `add_library()` -> `add_executable()` -> `target_link_libraries()` -> `set_property()` -> `set_target_properties()`.

## Dependencies
Directly referenced dependencies from the file content are `obj1.c`, `testobj1.c`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-RPATH-all-check.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences; binary-format and platform differences can make path-rewrite expectations brittle.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-RPATH-all-check.cmake`.
