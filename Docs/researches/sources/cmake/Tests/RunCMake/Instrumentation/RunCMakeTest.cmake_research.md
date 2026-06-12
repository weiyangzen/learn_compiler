# Research: sources/cmake/Tests/RunCMake/Instrumentation/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `instrument`. Primary CMake commands: `cmake_minimum_required, include, function, set, cmake_parse_arguments, configure_file, if, file`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR, config, OPTIONS, ARGN, RunCMake_BINARY_DIR, test, RunCMake_TEST_BINARY_DIR, v1, RunCMake_SOURCE_DIR, schema_validate_result`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `include, function, set, cmake_parse_arguments, configure_file` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `/.cmake, /initial.cmake.in, /initial.cmake, /hook.cmake, .json.in, /default.cmake, /CMakePresets.json.in, /CMakePresets.json`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `Instrumentation` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases. Larger fixture or harness files are harder to review and can accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, include, function, set, cmake_parse_arguments, configure_file`. Companion artifacts mentioned in-file: `/.cmake, /initial.cmake.in, /initial.cmake, /hook.cmake, .json.in, /default.cmake`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: cmake_minimum_required(VERSION 4.3) include(RunCMake) function(instrument test)
