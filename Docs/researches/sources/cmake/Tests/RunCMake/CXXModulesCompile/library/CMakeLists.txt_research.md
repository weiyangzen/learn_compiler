# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/library/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `library`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: target_sources, include, cmake_minimum_required, project, add_library, generate_export_header, target_compile_features, if, endif, add_executable. Key variables: CMAKE_CURRENT_BINARY_DIR, CMAKE_CURRENT_SOURCE_DIR, CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/library/cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/${CMAKE_CURRENT_BINARY_DIR}/library_export.h, /../cxx-modules-rules.cmake, /library_export.h, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/importable.ixx, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/importable.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/FILES src.cpp, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/main.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/library` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
experimental C++ modules plumbing and compiler-specific flags can drift quickly. package/export integration couples the scenario to target metadata and installation layout.

## Test/Build Signals
Build/test signals come from commands such as target_sources, include, cmake_minimum_required, project, add_library, generate_export_header, target_compile_features, if. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/library/cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/${CMAKE_CURRENT_BINARY_DIR}/library_export.h, /../cxx-modules-rules.cmake, /library_export.h, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/importable.ixx, sources/cmake/Tests/RunCMake/CXXModulesCompile/library/importable.cxx. File snapshot: cmake_minimum_required(VERSION 3.24...3.28) project(cxx_modules_library CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") include(GenerateExportHeader) add_library(library)
