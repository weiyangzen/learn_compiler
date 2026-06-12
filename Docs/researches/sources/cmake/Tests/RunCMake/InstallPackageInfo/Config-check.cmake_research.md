# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/Config-check.cmake

## Purpose
This post-run verification script validates the `Config` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Defined macros/functions: `check_config`. Primary CMake commands: `include, set, macro, string, file, expect_value, endmacro, if`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, RunCMake_BINARY_DIR, CONFIG, out_dir, CONFIG_LOWER, content`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `set, macro, string, file, expect_value` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`. Referenced companion files: `/Assertions.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InstallPackageInfo` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `Config-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, set, macro, string, file, expect_value`. Companion artifacts mentioned in-file: `/Assertions.cmake`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake) set(out_dir "${RunCMake_BINARY_DIR}/Config-build/CMakeFiles/Export/510c5684a4a8a792eadfb55bc9744983") macro(check_config CONFIG)
