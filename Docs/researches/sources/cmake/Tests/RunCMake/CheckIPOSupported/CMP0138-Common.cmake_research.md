# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/CMP0138-Common.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: string, enable_language, check_ipo_supported, file, foreach, message, endforeach. Key variables: CMAKE_CURRENT_BINARY_DIR, CMAKE_C_FLAGS, CMAKE_C_FLAGS_DEBUG.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CheckIPOSupported/${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/_CMakeLTOTest-C/bin/CMakeCache.txt, /CMakeFiles/_CMakeLTOTest-C/bin/CMakeCache.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as string, enable_language, check_ipo_supported, file, foreach, message, endforeach. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CheckIPOSupported/${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/_CMakeLTOTest-C/bin/CMakeCache.txt, /CMakeFiles/_CMakeLTOTest-C/bin/CMakeCache.txt. File snapshot: enable_language(C) string(APPEND CMAKE_C_FLAGS " -DFOO") string(APPEND CMAKE_C_FLAGS_DEBUG " -DBAR") check_ipo_supported(RESULT ipo_supported) file(STRINGS "${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/_CMakeLTOTest-C/bin/CMakeCache.txt"
