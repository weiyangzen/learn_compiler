# Research: sources/cmake/Tests/RunCMake/LinkLibrariesStrategy/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_strategy`. Primary CMake commands: `cmake_minimum_required, include, if, set, else, endif, run_cmake, function`. Key variables referenced: `RunCMake_BINARY_DIR, cmp0179_states, case, cmp0179, CMAKE_COMMAND, RunCMake_TEST_BINARY_DIR, exe`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `cmake_minimum_required` and continues through `include, if, set, else, endif` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake, ${RunCMake_BINARY_DIR}/Inspect-build/info.cmake`. Referenced companion files: `/Inspect-build/info.cmake, -stderr-dedup-reverse.txt, -stderr-dedup.txt, -run-stdout-dedup-reverse.txt, -run-stdout-dedup.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkLibrariesStrategy` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `cmake_minimum_required, include, if, set, else, endif`. Companion artifacts mentioned in-file: `/Inspect-build/info.cmake, -stderr-dedup-reverse.txt, -stderr-dedup.txt, -run-stdout-dedup-reverse.txt, -run-stdout-dedup.txt`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: cmake_minimum_required(VERSION 3.30) include(RunCMake) if(RunCMake_GENERATOR_IS_MULTI_CONFIG)
