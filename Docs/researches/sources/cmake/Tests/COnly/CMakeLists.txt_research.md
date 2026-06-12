# Research: sources/cmake/Tests/COnly/CMakeLists.txt

## Purpose
This `CMakeLists.txt` defines a small build graph used as a regression fixture. The file exists to exercise specific CMake behavior with minimal targets and explicit checks.

## Important APIs/Data Structures
Build graph nodes introduced here: `testc1`, `testc2`, `testCModule`, `COnly`. Primary CMake commands exercised: `cmake_minimum_required`, `project`, `set`, `add_library`, `add_executable`, `target_link_libraries`. Important variables/data holders include `CMAKE_DEBUG_POSTFIX`.

## Control Flow
The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
This file has no deep local dependency graph; it relies primarily on the surrounding CMake test harness and standard toolchain behavior.

## Integration Points
It integrates with the build graph through lightweight fixture targets whose names become link, install, or packaging inputs elsewhere.

## Risks
The file is part of a regression-oriented test area, so its main risk is unintended semantic drift relative to the harness that consumes it.

## Test/Build Signals
The surrounding harness supplies the final pass/fail signal for this fixture.
