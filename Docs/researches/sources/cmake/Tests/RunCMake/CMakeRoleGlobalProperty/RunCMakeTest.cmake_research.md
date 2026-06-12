# Research: sources/cmake/Tests/RunCMake/CMakeRoleGlobalProperty/RunCMakeTest.cmake

## Purpose
This CMake script implements the `RunCMakeTest` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`include`, `run_cmake`, `file`, `run_cmake_command`, `run_ctest`), locally defined helper entry points (no locally defined functions/macros), and the scenario state carried in variables such as few persistent variables. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it hands execution to the RunCMake harness via `Project`, `ProjectBuild`, `Script`, `FindPackage`, `BuildAndTest`.

## Dependencies
Dependencies are limited to the listed subset and center on included modules `RunCMake`, `RunCTest`.

## Integration Points
Integration points are broad: this file is the directory entry point that orchestrates many sibling scenarios, configures per-test directories, and connects scenario scripts to the generic `RunCMake` module.

## Risks
Risks include helper includes centralize behavior, so a shared helper change can invalidate many sibling scenarios at once.

## Test/Build Signals
## Test/build signals
explicit harness invocations show which named scenarios are exercised.
