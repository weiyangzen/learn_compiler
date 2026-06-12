# Research: sources/cmake/Tests/RunCMake/LinkerSelection/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_cmake_and_build`. Primary CMake commands: `include, run_cmake, if, set, else, endif, find_program, macro`. Key variables referenced: `LINKER_NAMES, test, CMake_TEST_CUDA, CMake_TEST_Swift, RunCMake_BINARY_DIR, CMAKE_COMMAND, ARGN`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake, if, set, else, endif` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkerSelection` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake, if, set, else, endif`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) run_cmake(InvalidLinkerType1) run_cmake(InvalidLinkerType2)
