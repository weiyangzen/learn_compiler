# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/FileSetHeaders-check.cmake

## Purpose
This post-run verification script validates the `FileSetHeaders` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `include, set, file, string, expect_array, expect_value, list, if`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, RunCMake_BINARY_DIR, out_dir, content, component, configs, config`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `set, file, string, expect_array, expect_value` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`. Referenced companion files: `/Assertions.cmake, /foo.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InstallPackageInfo` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `FileSetHeaders-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, set, file, string, expect_array, expect_value`. Companion artifacts mentioned in-file: `/Assertions.cmake, /foo.c`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake) set(out_dir "${RunCMake_BINARY_DIR}/FileSetHeaders-build/CMakeFiles/Export/510c5684a4a8a792eadfb55bc9744983") file(READ "${out_dir}/foo.cps" content)
