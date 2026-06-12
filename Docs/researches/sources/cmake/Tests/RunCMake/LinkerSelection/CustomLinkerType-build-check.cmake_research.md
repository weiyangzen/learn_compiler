# Research: sources/cmake/Tests/RunCMake/LinkerSelection/CustomLinkerType-build-check.cmake

## Purpose
This post-run verification script validates the `CustomLinkerType-build` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `include`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/LinkerType-validation.cmake`. Referenced companion files: `/LinkerType-validation.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `LinkerSelection` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `CustomLinkerType-build-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `include`. Companion artifacts mentioned in-file: `/LinkerType-validation.cmake`. File snapshot: include("${CMAKE_CURRENT_LIST_DIR}/LinkerType-validation.cmake")
