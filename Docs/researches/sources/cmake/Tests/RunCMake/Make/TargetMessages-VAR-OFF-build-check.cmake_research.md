# Research: sources/cmake/Tests/RunCMake/Make/TargetMessages-VAR-OFF-build-check.cmake

## Purpose
This post-run verification script validates the `TargetMessages-VAR-OFF-build` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `set, include`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `include` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/TargetMessages-validation.cmake`. Referenced companion files: `/TargetMessages-validation.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `Make` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `TargetMessages-VAR-OFF-build-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `set, include`. Companion artifacts mentioned in-file: `/TargetMessages-validation.cmake`. File snapshot: set (CHECK_TARGET_MESSAGES OFF) include ("${CMAKE_CURRENT_LIST_DIR}/TargetMessages-validation.cmake")
