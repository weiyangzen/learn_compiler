# Research: sources/cmake/Tests/RunCMake/Ninja/CustomCommandDepfile-check.cmake

## Purpose
This post-run verification script validates the `CustomCommandDepfile` scenario by inspecting generated files, install output, or cached state after the main CMake step has completed.

## Important APIs/Data Structures
Defined macros/functions: `_run_ninja`. Primary CMake commands: `set, file, if, string, list, endif, function, execute_process`. Key variables referenced: `RunCMake_BINARY_DIR, log, build_file, no_test_d, no_test_Debug_d, RunCMake_MAKE_PROGRAM, ARGN, dir, ninja_stdout, ninja_stderr`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `file, if, string, list, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `hello.copy.c, hello.copy2.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates after the main `Ninja` scenario runs, usually via `RunCMakeTest.cmake`, and turns generated artifacts into pass/fail assertions for `CustomCommandDepfile-check.cmake`.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `set, file, if, string, list, endif`. Companion artifacts mentioned in-file: `hello.copy.c, hello.copy2.c`. File snapshot: set(log "${RunCMake_BINARY_DIR}/CustomCommandDepfile-build/build.ninja") file(READ "${log}" build_file) set(RunCMake_TEST_FAILED)
