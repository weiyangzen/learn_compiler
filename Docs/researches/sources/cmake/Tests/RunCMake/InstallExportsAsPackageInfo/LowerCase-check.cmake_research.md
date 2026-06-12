# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/LowerCase-check.cmake

## Purpose
This post-run verification script validates the `LowerCase` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Defined macros/functions: `expect_in_list`. Primary CMake commands: `include, set, function, list, if, endif, endfunction, file`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, RunCMake_BINARY_DIR, list, value, index, out_dir, content`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `set, function, list, if, endif` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`. Referenced companion files: `/Assertions.cmake, farm.c, farm-extra.c, /farm.c, /farm-extra.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InstallExportsAsPackageInfo` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `LowerCase-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, set, function, list, if, endif`. Companion artifacts mentioned in-file: `/Assertions.cmake, farm.c, farm-extra.c, /farm.c, /farm-extra.c`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake) set(out_dir "${RunCMake_BINARY_DIR}/LowerCase-build/CMakeFiles/Export/510c5684a4a8a792eadfb55bc9744983") function(expect_in_list list value)
