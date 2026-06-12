# Research: sources/cmake/Tests/RunCMake/CheckModules/RunCMakeTest.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckModules`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: run_cmake, set, run_cmake_command, block, endblock, unset, run_cmake_with_options, include. Key variables: CMAKE_COMMAND, CMAKE_CTEST_COMMAND, RunCMake, RunCMake_BINARY_DIR, RunCMake_TEST_BINARY_DIR, RunCMake_TEST_NO_CLEAN, RunCMake_TEST_OUTPUT_MERGE, RunCMake_TEST_VARIANT_DESCRIPTION.

## Control Flow
Control flow is top-to-bottom and harness-centric: it includes `RunCMake`, then dispatches scenario files through `run_cmake`, `run_cmake_with_options`, or `run_cmake_command`. Conditional blocks gate cases by platform, enabled language, or generator capability, making this file the directory-level scheduler.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckModules` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as run_cmake, set, run_cmake_command, block, endblock, unset, run_cmake_with_options, include. File snapshot: include(RunCMake) run_cmake(CMP0075) run_cmake(CheckStructHasMemberOk) run_cmake(CheckStructHasMemberUnknownLanguage) run_cmake(CheckStructHasMemberMissingLanguage)
