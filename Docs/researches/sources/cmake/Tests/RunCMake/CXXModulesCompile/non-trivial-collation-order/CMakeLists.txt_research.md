# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `non-trivial-collation-order`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Defined helpers: get_random_index, shuffle_list. Primary commands: set, if, endif, math, target_sources, target_link_libraries, include, function, endfunction, foreach. Key variables: CMAKE_CURRENT_SOURCE_DIR, CMAKE_CXX_COMPILER_ID, CMAKE_MATCH_1, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/partition_level.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf1.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf3.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf4.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf2.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf5.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
experimental C++ modules plumbing and compiler-specific flags can drift quickly. assertions are wording- and path-sensitive, so harmless output churn can break the test. package/export integration couples the scenario to target metadata and installation layout.

## Test/Build Signals
Build/test signals come from commands such as set, if, endif, math, target_sources, target_link_libraries, include, function. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/partition_level.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf1.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf3.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/non-trivial-collation-order/partition_level/intf4.cxx. File snapshot: cmake_minimum_required(VERSION 3.24...3.28) project(cxx_modules_non_trivial_collation_order CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") if (CMAKE_CXX_COMPILER_ID MATCHES "Clang")   include(CheckCompilerFlag)
