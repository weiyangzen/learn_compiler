# Research: sources/cmake/Tests/RunCMake/CMakePackage/RunCMakeTest.cmake

## Purpose
This CMake script implements the `RunCMakeTest` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`include`, `if`, `set`, `endif`, `run_cmake_with_options`, `function`, `string`, `run_cmake_command`), locally defined helper entry points (`function apple_export`, `function apple_import`), and the scenario state carried in variables such as `maybe_CMAKE_BUILD_TYPE`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `macos_archs`, `tvos_sim_archs`, `watch_sim_archs`, `select_archs`, `watch_archs`, `enable_visionos`, `apple_install`. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it defines reusable helpers before invoking the actual scenario; it gates behavior behind 15 conditional block(s); it iterates across scenario variants in 2 loop(s); it hands execution to the RunCMake harness via `NestedConfigFile`, `apple-export-${platform}`, `apple-export-${platform}-build`, `apple-export-${platform}-install`, `apple-import-${platform}`, `apple-import-${platform}-build`.

## Dependencies
Dependencies are limited to the listed subset and center on included modules `RunCMake`.

## Integration Points
Integration points are broad: this file is the directory entry point that orchestrates many sibling scenarios, configures per-test directories, and connects scenario scripts to the generic `RunCMake` module.

## Risks
Risks include conditioned behavior can silently reduce coverage on unsupported platforms or generators; loop-generated scenarios can drift if one variant needs special handling; helper includes centralize behavior, so a shared helper change can invalidate many sibling scenarios at once; Apple SDK, architecture, and Xcode version assumptions make the scenario especially host-sensitive.

## Test/Build Signals
## Test/build signals
explicit harness invocations show which named scenarios are exercised; diagnostic/status messages expose stable observable text.
