# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `generated`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: cmake_minimum_required, project, include, add_custom_command, add_executable, target_sources, target_compile_features, add_test. Key variables: CMAKE_COMMAND, CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/${CMAKE_CURRENT_BINARY_DIR}/importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/${CMAKE_CURRENT_SOURCE_DIR}/importable.cxx.in, /../cxx-modules-rules.cmake, /importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/main.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/generated` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
experimental C++ modules plumbing and compiler-specific flags can drift quickly.

## Test/Build Signals
Build/test signals come from commands such as cmake_minimum_required, project, include, add_custom_command, add_executable, target_sources, target_compile_features, add_test. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/${CMAKE_CURRENT_BINARY_DIR}/importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/${CMAKE_CURRENT_SOURCE_DIR}/importable.cxx.in, /../cxx-modules-rules.cmake, /importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/generated/importable.cxx. File snapshot: cmake_minimum_required(VERSION 3.24...3.28) project(cxx_modules_generated CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") add_custom_command(   OUTPUT  "${CMAKE_CURRENT_BINARY_DIR}/importable.cxx"
