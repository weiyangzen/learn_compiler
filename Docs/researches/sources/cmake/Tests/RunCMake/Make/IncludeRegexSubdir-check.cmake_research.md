# Research: sources/cmake/Tests/RunCMake/Make/IncludeRegexSubdir-check.cmake

## Purpose
This post-run verification script validates the `IncludeRegexSubdir` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Primary CMake commands: `include, if, set, endif`. Key variables referenced: `RunCMake_TEST_BINARY_DIR, CMAKE_C_INCLUDE_REGEX_SCAN`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `if, set, endif` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `${RunCMake_TEST_BINARY_DIR}/IncludeRegexSubdir/CMakeFiles/CMakeDirectoryInformation.cmake`. Referenced companion files: `/IncludeRegexSubdir/CMakeFiles/CMakeDirectoryInformation.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `Make` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `IncludeRegexSubdir-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, if, set, endif`. Companion artifacts mentioned in-file: `/IncludeRegexSubdir/CMakeFiles/CMakeDirectoryInformation.cmake`. File snapshot: include("${RunCMake_TEST_BINARY_DIR}/IncludeRegexSubdir/CMakeFiles/CMakeDirectoryInformation.cmake" OPTIONAL) if(NOT CMAKE_C_INCLUDE_REGEX_SCAN STREQUAL "^custom_include_regex$") set(RunCMake_TEST_FAILED "CMAKE_C_INCLUDE_REGEX_SCAN has unexpected value:\n \"${CMAKE_C_INCLUDE_REGEX_SCAN}\"")
