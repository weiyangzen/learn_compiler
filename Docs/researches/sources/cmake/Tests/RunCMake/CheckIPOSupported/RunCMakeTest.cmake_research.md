# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/RunCMakeTest.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: run_cmake, include, if, endif. Key variables: RunCMake, RunCMake_BINARY_DIR.

## Control Flow
Control flow is top-to-bottom and harness-centric: it includes `RunCMake`, then dispatches scenario files through `run_cmake`, `run_cmake_with_options`, or `run_cmake_command`. Conditional blocks gate cases by platform, enabled language, or generator capability, making this file the directory-level scheduler.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckIPOSupported/${RunCMake_BINARY_DIR}/Inspect-build/info.cmake, /Inspect-build/info.cmake. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as run_cmake, include, if, endif. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckIPOSupported/${RunCMake_BINARY_DIR}/Inspect-build/info.cmake, /Inspect-build/info.cmake. File snapshot: include(RunCMake) run_cmake(Inspect) include("${RunCMake_BINARY_DIR}/Inspect-build/info.cmake") run_cmake(unparsed-arguments) run_cmake(user-lang-unknown)
