# Research: sources/cmake/Tests/RunCMake/LinkWarningAsError/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_link_warn`. Primary CMake commands: `include, if, string, set, endif, run_cmake, function, run_cmake_with_options`. Key variables referenced: `cflags, ldflags, RunCMake_BINARY_DIR, test, ARGN, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `if, string, set, endif, run_cmake` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `CMakeCache.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkWarningAsError` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, if, string, set, endif, run_cmake`. Companion artifacts mentioned in-file: `CMakeCache.txt`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) # Isolate test cases from the caller's environment. if(DEFINED ENV{CFLAGS})
