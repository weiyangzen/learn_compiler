# Research: sources/cmake/Tests/RunCMake/LinkerLauncher/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_linker_launcher, run_linker_launcher_env`. Primary CMake commands: `include, function, set, file, run_cmake, if, endif, run_cmake_command`. Key variables referenced: `lang, RunCMake_BINARY_DIR, RunCMake_TEST_BINARY_DIR, RunCMake_GENERATOR, CMAKE_COMMAND, verbose_args, core_lang, langs`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `function, set, file, run_cmake, if` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `LinkerLauncher` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include, function, set, file, run_cmake, if`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) function(run_linker_launcher lang) # Preserve build tree so we can reuse it for the ${lang}-Build subtest below
