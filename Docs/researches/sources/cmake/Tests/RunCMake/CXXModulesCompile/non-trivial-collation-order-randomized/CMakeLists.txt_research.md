# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order-randomized/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `non-trivial-collation-order-randomized`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: cmake_minimum_required, project, include, set, add_subdirectory. Key variables: CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order-randomized/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order-randomized` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as cmake_minimum_required, project, include, set, add_subdirectory. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order-randomized/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake. File snapshot: cmake_minimum_required(VERSION 3.24...3.28) project(cxx_modules_non_trivial_collation_order_randomized CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") set(non_trivial_collation_order_randomized TRUE) add_subdirectory("${CMAKE_CURRENT_SOURCE_D...
