# Research: sources/cmake/Tests/RunCMake/LinkFlags/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_cmake_target`. Primary CMake commands: `include, macro, set, run_cmake_command, unset, endmacro, if, endif`. Key variables referenced: `RunCMake_BINARY_DIR, test, subtest, CMAKE_COMMAND, ARGN`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `macro, set, run_cmake_command, unset, endmacro` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkFlags` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, macro, set, run_cmake_command, unset, endmacro`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) macro(run_cmake_target test subtest) set(RunCMake_TEST_BINARY_DIR ${RunCMake_BINARY_DIR}/${test}-build)
