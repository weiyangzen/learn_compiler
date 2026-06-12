# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `try-run`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: if, message, endif, cmake_minimum_required, project, include, try_run. Key variables: CMAKE_CURRENT_LIST_DIR, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/${CMAKE_CURRENT_LIST_DIR}/importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/${CMAKE_CURRENT_LIST_DIR}/main.cxx, /../cxx-modules-rules.cmake, /importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/main.cxx, /main.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as if, message, endif, cmake_minimum_required, project, include, try_run. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/${CMAKE_CURRENT_LIST_DIR}/importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/${CMAKE_CURRENT_LIST_DIR}/main.cxx, /../cxx-modules-rules.cmake, /importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/try-run/main.cxx. File snapshot: cmake_minimum_required(VERSION 3.24...3.28) project(cxx_modules_try_run CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") try_run(can_run_modules_result can_compile_modules   SOURCES_TYPE CXX_MODULE
