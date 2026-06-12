# Research: sources/cmake/Tests/RunCMake/install/TARGETS-FILE_RPATH_CHANGE-old_rpath.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `add_library()`, `set()`, `add_executable()`, `target_link_libraries()`, `install()`. Notable variables/properties: `CMAKE_BUILD_RPATH_USE_ORIGIN`, `CMAKE_INSTALL_RPATH`, `TARGETS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `add_library()` -> `set()` -> `add_executable()` -> `target_link_libraries()` -> `set()` -> `add_executable()` -> `target_link_libraries()`.

## Dependencies
Directly referenced dependencies from the file content are `obj1.c`, `main.c`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-FILE_RPATH_CHANGE-old_rpath-check.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences; binary-format and platform differences can make path-rewrite expectations brittle.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-FILE_RPATH_CHANGE-old_rpath-check.cmake`.
