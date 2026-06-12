# Research: sources/cmake/Tests/RunCMake/LanguageStandards/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_StdLatest`. Primary CMake commands: `include, run_cmake, function, set, run_cmake_command, endfunction, if, run_StdLatest`. Key variables referenced: `RunCMake_BINARY_DIR, lang, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `run_cmake, function, set, run_cmake_command, endfunction` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake, ${RunCMake_BINARY_DIR}/Inspect-build/info.cmake`. Referenced companion files: `/Inspect-build/info.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LanguageStandards` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, run_cmake, function, set, run_cmake_command, endfunction`. Companion artifacts mentioned in-file: `/Inspect-build/info.cmake`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) # Detect information from the toolchain: # - CMAKE_C_STANDARD_DEFAULT
