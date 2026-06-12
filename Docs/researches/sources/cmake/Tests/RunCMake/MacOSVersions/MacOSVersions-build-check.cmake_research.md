# Research: sources/cmake/Tests/RunCMake/MacOSVersions/MacOSVersions-build-check.cmake

## Purpose
This post-run verification script validates the `MacOSVersions-build` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `set, if, endif, return, execute_process, string, foreach, endforeach`. Key variables referenced: `RunCMake_TEST_BINARY_DIR, cfg_dir, lib, err, out, ver`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `if, endif, return, execute_process, string` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `MacOSVersions` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `MacOSVersions-build-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `set, if, endif, return, execute_process, string`. File snapshot: set(cfg_dir) if(RunCMake_GENERATOR_IS_MULTI_CONFIG) set(cfg_dir /Debug)
