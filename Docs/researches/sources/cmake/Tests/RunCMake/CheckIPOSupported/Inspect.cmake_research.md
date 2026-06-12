# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/Inspect.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: set, enable_language, file. Key variables: CMAKE_CURRENT_BINARY_DIR.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckIPOSupported/${CMAKE_CURRENT_BINARY_DIR}/info.cmake, /info.cmake. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
The main risk is brittleness: small generator, policy, or diagnostic changes can invalidate the scenario without changing the intended feature semantics.

## Test/Build Signals
Build/test signals come from commands such as set, enable_language, file. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckIPOSupported/${CMAKE_CURRENT_BINARY_DIR}/info.cmake, /info.cmake. File snapshot: enable_language(C) file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/info.cmake" " set(_CMAKE_C_IPO_SUPPORTED_BY_CMAKE \"${_CMAKE_C_IPO_SUPPORTED_BY_CMAKE}\") set(_CMAKE_C_IPO_MAY_BE_SUPPORTED_BY_COMPILER \"${_CMAKE_C_IPO_MAY_BE_SUPPORTED_BY_COMPILER}\") ")
