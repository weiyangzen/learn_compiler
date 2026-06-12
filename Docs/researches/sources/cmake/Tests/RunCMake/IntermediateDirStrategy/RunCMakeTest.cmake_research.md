# Research: sources/cmake/Tests/RunCMake/IntermediateDirStrategy/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_cmake_intdir_strategy, run_install_test`. Primary CMake commands: `include, function, if, set, elseif, else, message, endif`. Key variables referenced: `kind, varname, strategy, base, RunCMake_BINARY_DIR, case, RunCMake_TEST_BINARY_DIR, CMAKE_COMMAND`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `function, if, set, elseif, else` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake, ${RunCMake_BINARY_DIR}/Inspect-build/info.cmake`. Referenced companion files: `/Inspect-build/info.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `IntermediateDirStrategy` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, function, if, set, elseif, else`. Companion artifacts mentioned in-file: `/Inspect-build/info.cmake`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) function(run_cmake_intdir_strategy base strategy kind) if (kind STREQUAL "Object")
