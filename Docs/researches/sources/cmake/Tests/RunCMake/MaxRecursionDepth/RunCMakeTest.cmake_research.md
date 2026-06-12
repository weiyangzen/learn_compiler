# Research: sources/cmake/Tests/RunCMake/MaxRecursionDepth/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_cmake_recursive, run_ctest_recursive`. Primary CMake commands: `include, unset, function, run_cmake_with_options, run_cmake_command, set, endfunction, run_ctest`. Key variables referenced: `name, CMAKE_CURRENT_LIST_DIR, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `unset, function, run_cmake_with_options, run_cmake_command, set` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake, RunCTest`. Referenced companion files: `/CMakeLists.txt, CTestScriptMode.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `MaxRecursionDepth` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, unset, function, run_cmake_with_options, run_cmake_command, set`. Companion artifacts mentioned in-file: `/CMakeLists.txt, CTestScriptMode.cmake`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) include(RunCTest) # Isolate this test from the caller's environment.
