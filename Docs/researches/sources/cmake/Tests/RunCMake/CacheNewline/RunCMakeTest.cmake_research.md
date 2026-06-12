# Research: sources/cmake/Tests/RunCMake/CacheNewline/RunCMakeTest.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CacheNewline`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Defined helpers: run_cmake_cache_newline_test. Primary commands: set, run_cmake, run_cmake_cache_newline_test, include, function, unset, run_cmake_command, endfunction, block, endblock. Key variables: CMAKE_COMMAND, RunCMake, RunCMake_BINARY_DIR, RunCMake_TEST_BINARY_DIR, RunCMake_TEST_NO_CLEAN, case.

## Control Flow
Control flow is top-to-bottom and harness-centric: it includes `RunCMake`, then dispatches scenario files through `run_cmake`, `run_cmake_with_options`, or `run_cmake_command`. Conditional blocks gate cases by platform, enabled language, or generator capability, making this file the directory-level scheduler.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CacheNewline/RunCMake-check-file CheckCache.cmake, sources/cmake/Tests/RunCMake/CacheNewline/Sanity check that the CMakeCache.txt. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CacheNewline` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as set, run_cmake, run_cmake_cache_newline_test, include, function, unset, run_cmake_command, endfunction. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CacheNewline/RunCMake-check-file CheckCache.cmake, sources/cmake/Tests/RunCMake/CacheNewline/Sanity check that the CMakeCache.txt. File snapshot: include(RunCMake) function(run_cmake_cache_newline_test case)   set(RunCMake-check-file CheckCache.cmake)   run_cmake(${case})   # Sanity check that the CMakeCache.txt is valid by trying to list variables.
