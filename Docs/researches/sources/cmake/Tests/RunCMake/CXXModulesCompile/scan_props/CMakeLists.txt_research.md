# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `scan_props`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: target_compile_definitions, set, set_property, string, add_executable, target_sources, target_compile_features, add_test, cmake_minimum_required, project. Key variables: CMAKE_CURRENT_SOURCE_DIR, CMAKE_CXX_MODULE_MAP_FLAG, CMAKE_CXX_SCANDEP_SOURCE, CMAKE_CXX_SCAN_FOR_MODULES, CMAKE_GENERATOR, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/SOURCE always_scan.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/SOURCE never_scan.ixx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/main.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/join.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/always_scan.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/never_scan.ixx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
experimental C++ modules plumbing and compiler-specific flags can drift quickly.

## Test/Build Signals
Build/test signals come from commands such as target_compile_definitions, set, set_property, string, add_executable, target_sources, target_compile_features, add_test. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/SOURCE always_scan.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/SOURCE never_scan.ixx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/main.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/scan_props/join.cxx. File snapshot: cmake_minimum_required(VERSION 3.24...3.28) project(scan_properties CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") set(scanning_control 1) if (CMAKE_GENERATOR MATCHES "Visual Studio")
