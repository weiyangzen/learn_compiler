# Research: sources/cmake/Tests/RunCMake/Make/RunCMakeTest.cmake

## Purpose
This harness driver enumerates scenarios for the directory and sequences configure/build/install/test sub-steps through the shared `RunCMake` infrastructure.

## Important APIs/Data Structures
Defined macros/functions: `run_TargetMessages, run_VerboseBuild, run_VerboseBuildShort, run_MakefileConflict, run_CMP0113, detect_jobserver_present, run_make_rule, run_CTestJobServer`. Primary CMake commands: `include, function, set, file, run_cmake, run_cmake_command, endfunction, run_TargetMessages`. Key variables referenced: `RunCMake_BINARY_DIR, case, RunCMake_TEST_BINARY_DIR, ARGN, CMAKE_COMMAND, _backup_lang, _backup_lc_messages, val, DETECT_JOBSERVER, rule`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include` and continues through `function, set, file, run_cmake, run_cmake_command` as conditions and helper calls permit.

## Dependencies
Included CMake modules: `RunCMake`. Referenced companion files: `VerboseBuild-build-watcom-stdout.txt, VerboseBuild-nowork-gnu-stdout.txt, VerboseBuildShort-build-watcom-stdout.txt, VerboseBuildShort-nowork-gnu-stdout.txt, -build-gnu-stderr.txt`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
This file is the integration hub for the `Make` directory. It binds individual scenarios, expected output files, and optional build/install/test follow-up actions into one harness entry point.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases. Larger fixture or harness files are harder to review and can accumulate coupled assumptions.

## Test/Build Signals
Build/test activity is implied through commands `include, function, set, file, run_cmake, run_cmake_command`. Companion artifacts mentioned in-file: `VerboseBuild-build-watcom-stdout.txt, VerboseBuild-nowork-gnu-stdout.txt, VerboseBuildShort-build-watcom-stdout.txt, VerboseBuildShort-nowork-gnu-stdout.txt, -build-gnu-stderr.txt`. This file is itself the directory-level signal map for which cases should configure, build, install, or fail. File snapshot: include(RunCMake) function(run_TargetMessages case) set(RunCMake_TEST_BINARY_DIR ${RunCMake_BINARY_DIR}/TargetMessages-${case}-build)
