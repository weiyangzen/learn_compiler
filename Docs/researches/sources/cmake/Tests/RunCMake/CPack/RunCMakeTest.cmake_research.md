# Research: sources/cmake/Tests/RunCMake/CPack/RunCMakeTest.cmake

## Purpose
This CMake script implements the `RunCMakeTest` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`cmake_minimum_required`, `include`, `find_program`, `run_cpack_test`, `if`, `endif`, `run_cpack_test_subtests`, `run_cpack_test_package_target`), locally defined helper entry points (no locally defined functions/macros), and the scenario state carried in variables such as `ENVIRONMENT`. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it gates behavior behind 7 conditional block(s); it hands execution to the RunCMake harness via `CUSTOM_BINARY_SPEC_FILE`, `CUSTOM_NAMES`, `AUTO_SUFFIXES`, `DEBUGINFO`, `DEFAULT_PERMISSIONS`, `DEPENDENCIES`.

## Dependencies
Dependencies are limited to the listed subset and center on included modules `RunCMake`, `${RunCMake_SOURCE_DIR}/CPackTestHelpers.cmake`; tool discovery via `DEBUGEDIT`, `BRPALT`; same-scenario fixtures `CPackTestHelpers.cmake`, `VerifyResult.cmake`, `CMakeLists.txt`.

## Integration Points
Integration points are broad: this file is the directory entry point that orchestrates many sibling scenarios, configures per-test directories, and connects scenario scripts to the generic `RunCMake` module.

## Risks
Risks include conditioned behavior can silently reduce coverage on unsupported platforms or generators; helper includes centralize behavior, so a shared helper change can invalidate many sibling scenarios at once; packager availability and host tool differences can cause false negatives despite correct scripting.

## Test/Build Signals
## Test/build signals
explicit harness invocations show which named scenarios are exercised; paired golden outputs define the expected result surface: `CMakeLists.txt`.
