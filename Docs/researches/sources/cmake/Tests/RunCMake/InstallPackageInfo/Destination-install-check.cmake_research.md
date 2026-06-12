# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/Destination-install-check.cmake

## Purpose
This post-run verification script validates the `Destination-install` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `include, file, expect_value`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, RunCMake_BINARY_DIR, content`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `file, expect_value` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake`. Referenced companion files: `/Assertions.cmake, /install/test/foo.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `InstallPackageInfo` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `Destination-install-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `include, file, expect_value`. Companion artifacts mentioned in-file: `/Assertions.cmake, /install/test/foo.c`. File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/Assertions.cmake) file(READ "${RunCMake_BINARY_DIR}/install/test/foo.cps" content) expect_value("${content}" "foo" "name")
