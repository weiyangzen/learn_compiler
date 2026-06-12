# Research: sources/cmake/Tests/RunCMake/LinkStatic/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_cmake_target`. Primary CMake commands: `include, run_cmake, macro, set, if, endif, run_cmake_command, unset`. Key variables referenced: `RunCMake_BINARY_DIR, test, subtest, CMAKE_COMMAND, target, ARGN`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake, macro, set, if, endif` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkStatic` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake, macro, set, if, endif`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) run_cmake(LINK_SEARCH_STATIC) macro(run_cmake_target test subtest target)
