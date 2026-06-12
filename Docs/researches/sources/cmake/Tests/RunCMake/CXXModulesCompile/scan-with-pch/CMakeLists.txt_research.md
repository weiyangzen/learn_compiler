# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `scan-with-pch`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: cmake_minimum_required, project, include, add_executable, target_sources, target_compile_features, target_precompile_headers, add_test. Key variables: CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/main.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/simple PRIVATE pch.h. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as cmake_minimum_required, project, include, add_executable, target_sources, target_compile_features, target_precompile_headers, add_test. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/main.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan-with-pch/simple PRIVATE pch.h. File snapshot: cmake_minimum_required(VERSION 3.28) project(cxx_modules_scan_with_pch CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") add_executable(simple) target_sources(simple
