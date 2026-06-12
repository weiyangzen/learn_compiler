# Research: sources/cmake/Tests/RunCMake/CMakePresetsBuild/RunCMakeTest.cmake

## Purpose
This CMake script implements the `RunCMakeTest` scenario inside the RunCMake subset. Its primary role is to configure, build, install, validate, or intentionally fail a focused behavior so the harness can assert specific preset, packaging, Apple platform, workflow, or CPack semantics.

## Important APIs/Data Structures
Important APIs/data structures are the CMake commands it exercises (`include`, `if`, `set`, `endif`, `function`, `file`, `configure_file`, `foreach`), locally defined helper entry points (`function run_cmake_build_presets`), and the scenario state carried in variables such as `RunCMake_GENERATOR`, `RunCMake_TEST_SOURCE_DIR`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_COMMAND_WORKING_DIRECTORY`, `RunCMake_TEST_NO_CLEAN`, `CASE_NAME`, `CASE_SOURCE_DIR`, `CMakePresetsBuild_FILE`, `_presets_file`, `CMakeUserPresets_FILE`. These variables are the effective data model because the test harness communicates expected behavior through cache entries, environment variables, and file paths rather than through custom objects.

## Control Flow
Control flow is linear at the file level: it defines reusable helpers before invoking the actual scenario; it gates behavior behind 10 conditional block(s); it iterates across scenario variants in 2 loop(s); it hands execution to the RunCMake harness via `"${name}-configure-${CONFIGURE_PRESET}"`, `${name}-build-${BUILD_PRESET}`, `Good`, `InvalidConfigurePreset`, `Condition`, `OtherCMakePresetsFile`.

## Dependencies
Dependencies are limited to the listed subset and center on included modules `RunCMake`; same-scenario fixtures `check.cmake`, `TestVariable.cmake`.

## Integration Points
Integration points are broad: this file is the directory entry point that orchestrates many sibling scenarios, configures per-test directories, and connects scenario scripts to the generic `RunCMake` module.

## Risks
Risks include conditioned behavior can silently reduce coverage on unsupported platforms or generators; loop-generated scenarios can drift if one variant needs special handling; helper includes centralize behavior, so a shared helper change can invalidate many sibling scenarios at once; preset schema/version assumptions can break when parser rules or supported fields evolve.

## Test/Build Signals
## Test/build signals
explicit harness invocations show which named scenarios are exercised.
