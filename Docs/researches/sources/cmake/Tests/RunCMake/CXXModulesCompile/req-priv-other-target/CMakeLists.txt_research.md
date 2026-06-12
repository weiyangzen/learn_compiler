# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/CMakeLists.txt

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `req-priv-other-target`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: cmake_minimum_required, project, include, add_library, target_sources, target_compile_features, add_executable, target_link_libraries, add_test. Key variables: CMAKE_SOURCE_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/PUBLIC FILE_SET pub TYPE CXX_MODULES FILES lib.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/PRIVATE FILE_SET priv TYPE CXX_MODULES FILES priv.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/exe main.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
experimental C++ modules plumbing and compiler-specific flags can drift quickly. package/export integration couples the scenario to target metadata and installation layout.

## Test/Build Signals
Build/test signals come from commands such as cmake_minimum_required, project, include, add_library, target_sources, target_compile_features, add_executable, target_link_libraries. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/cxx-modules-rules.cmake, /../cxx-modules-rules.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/PUBLIC FILE_SET pub TYPE CXX_MODULES FILES lib.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/PRIVATE FILE_SET priv TYPE CXX_MODULES FILES priv.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/req-priv-other-target/exe main.cxx. File snapshot: cmake_minimum_required(VERSION 3.26...3.28) project(req_private_other_target CXX) include("${CMAKE_SOURCE_DIR}/../cxx-modules-rules.cmake") add_library(lib) target_sources(lib
