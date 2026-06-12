# Research: sources/cmake/Tests/RunCMake/install/TARGETS-Defaults-Cache.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `install` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `set()`, `add_executable()`, `add_library()`, `set_property()`, `install()`. Notable variables/properties: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `TARGET`, `CMAKE_CURRENT_SOURCE_DIR`, `TARGETS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `set()` -> `add_executable()` -> `add_library()` -> `set_property()` -> `add_library()` -> `set_property()` -> `add_library()`.

## Dependencies
Directly referenced dependencies from the file content are `main.c`, `obj1.c`, `obj3.h`, `obj3.c`, `obj4.c`, `obj4.h`, `obj5.c`, `obj5.h`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: filesystem assertions are sensitive to generator-specific artifact names and install layout differences.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
