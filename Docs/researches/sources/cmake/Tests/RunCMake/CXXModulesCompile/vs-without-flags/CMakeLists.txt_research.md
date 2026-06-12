# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `vs-without-flags`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: set, cmake_minimum_required, project, include, add_executable, target_sources, add_test. Key variables: CMAKE_CURRENT_SOURCE_DIR, CMAKE_CXX_EXTENSIONS, CMAKE_CXX_SCAN_FOR_MODULES, CMAKE_CXX_STANDARD, CMAKE_CXX_STANDARD_REQUIRED, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/main.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/module.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
experimental C++ modules plumbing and compiler-specific flags can drift quickly.

## Test/Build Signals
Build/test signals come from commands such as set, cmake_minimum_required, project, include, add_executable, target_sources, add_test. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/main.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/vs-without-flags/module.cxx. File snapshot: cmake_minimum_required(VERSION 3.28) project(cxx_modules_vs_without_flags CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") set(CMAKE_CXX_STANDARD 20) set(CMAKE_CXX_STANDARD_REQUIRED ON)
