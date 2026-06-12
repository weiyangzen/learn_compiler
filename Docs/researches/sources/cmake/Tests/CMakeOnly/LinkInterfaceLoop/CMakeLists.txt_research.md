# Research: sources/cmake/Tests/CMakeOnly/LinkInterfaceLoop/CMakeLists.txt

## Purpose
This `CMakeLists.txt` defines a small build graph used as a regression fixture. The file exists to exercise specific CMake behavior with minimal targets and explicit checks.

## Important APIs/Data Structures
Build graph nodes introduced here: `A`, `B`, `C`, `main`. Primary CMake commands exercised: `cmake_minimum_required`, `project`, `add_library`, `set_target_properties`, `set_property`, `target_link_libraries`, `add_executable`.

## Control Flow
The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
This file has no deep local dependency graph; it relies primarily on the surrounding CMake test harness and standard toolchain behavior.

## Integration Points
It integrates with the build graph through lightweight fixture targets whose names become link, install, or packaging inputs elsewhere.

## Risks
The scenario is intentionally malformed to exercise cycle handling, so regressions may surface as hangs rather than clean failures.

## Test/Build Signals
The surrounding harness supplies the final pass/fail signal for this fixture.
