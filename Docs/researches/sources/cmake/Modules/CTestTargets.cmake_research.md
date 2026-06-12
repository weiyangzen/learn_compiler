# Research: sources/cmake/Modules/CTestTargets.cmake

## Purpose
Creates the legacy CTest dashboard targets and configuration files that let a configured build tree drive `Experimental`, `Nightly`, `Continuous`, and related submission workflows.

## Important APIs/Data Structures
Important entry points are side-effect APIs rather than functions: `configure_file()` emits `CTestConfiguration.ini` or `DartConfiguration.tcl` and `CMakeFiles/CTestScript.cmake`; `add_custom_target()` creates dashboard targets; global property `CTEST_TARGETS_ADDED` prevents duplicate target creation. Important data includes TLS-related variables and `CTEST_TEST_TARGET_ALIAS`.

## Control Flow
The file first refuses direct inclusion and inclusion before `project()`. It prepares testing directories, finds `ctest`, copies TLS configuration from cache or environment, optionally resolves LLVM coverage helpers, configures script files, then adds global dashboard targets once per build tree. Multi-config generators get `-C $<CONFIG>`, and Make/Ninja/FASTBuild generators receive additional granular action targets.

## Dependencies
The module depends on `RUN_FROM_CTEST_OR_DART`, `PROJECT_BINARY_DIR`, `CMAKE_ROOT`, `CMAKE_COMMAND`, generator properties, and a working `ctest` executable. It also consumes `CTEST_NEW_FORMAT`, `CTEST_TEST_COVERAGE_TOOL`, and the TLS variables copied from `CMAKE_*` or the environment.

## Integration Points
It sits at the interface between `include(CTest)` during project configuration and later build-tool invocations of dashboard targets. The configured helper scripts are then executed by `ctest -S` from inside custom targets.

## Risks
This module mutates the configured target set and assumes a particular dashboard layout under `Testing/Temporary` and `CMakeFiles`. A typo-like variable mismatch around the LLVM coverage executable path also makes this area easy to break if the surrounding coverage workflow changes.

## Test/Build Signals
Success is visible as generated dashboard targets, emitted `CTestScript.cmake` and configuration files, and runnable `ctest` custom targets. Errors are explicit fatal messages for invalid inclusion order or missing prerequisites.
