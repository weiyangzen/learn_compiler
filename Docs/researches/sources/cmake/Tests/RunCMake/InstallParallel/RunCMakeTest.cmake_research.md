# Research: sources/cmake/Tests/RunCMake/InstallParallel/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `install_test`. Primary CMake commands: `include, function, cmake_parse_arguments, set, if, list, endif, run_cmake`. Key variables referenced: `ARGN, RunCMake_BINARY_DIR, test, ARGS_PARALLEL, ARGS_COMPONENT, CMAKE_COMMAND, RunCMake_TEST_BINARY_DIR, ARGS_ARGS, COMPONENT_HASH, INSTALL_MANIFEST`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `function, cmake_parse_arguments, set, if, list` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `/CMakeFiles/cmake.c, check-num-installs.cmake, install_manifest.txt, check-manifest.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `InstallParallel` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, function, cmake_parse_arguments, set, if, list`. Companion artifacts mentioned in-file: `/CMakeFiles/cmake.c, check-num-installs.cmake, install_manifest.txt, check-manifest.cmake`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) function(install_test test) cmake_parse_arguments(ARGS "PARALLEL;NINJA;TOUCH_CACHE" "ARGS;COMPONENT" "" ${ARGN})
