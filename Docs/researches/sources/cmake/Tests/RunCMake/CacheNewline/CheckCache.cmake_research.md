# Research: sources/cmake/Tests/RunCMake/CacheNewline/CheckCache.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CacheNewline`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: string, set, if, endif, file, message. Key variables: RunCMake_TEST_BINARY_DIR, RunCMake_TEST_FAILED, RunCMake_TEST_SOURCE_DIR, case.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CacheNewline/${RunCMake_TEST_SOURCE_DIR}/${case}-CMakeCacheRegex.txt, sources/cmake/Tests/RunCMake/CacheNewline/${RunCMake_TEST_BINARY_DIR}/CMakeCache.txt, sources/cmake/Tests/RunCMake/CacheNewline/Could not find ${RunCMake_TEST_SOURCE_DIR}/${case}-CMakeCacheRegex.txt, sources/cmake/Tests/RunCMake/CacheNewline/-CMakeCacheRegex.txt, /CMakeCache.txt, sources/cmake/Tests/RunCMake/CacheNewline/CMakeCache.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CacheNewline` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as string, set, if, endif, file, message. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CacheNewline/${RunCMake_TEST_SOURCE_DIR}/${case}-CMakeCacheRegex.txt, sources/cmake/Tests/RunCMake/CacheNewline/${RunCMake_TEST_BINARY_DIR}/CMakeCache.txt, sources/cmake/Tests/RunCMake/CacheNewline/Could not find ${RunCMake_TEST_SOURCE_DIR}/${case}-CMakeCacheRegex.txt, sources/cmake/Tests/RunCMake/CacheNewline/-CMakeCacheRegex.txt, /CMakeCache.txt, sources/cmake/Tests/RunCMake/CacheNewline/CMakeCache.txt. File snapshot: set(CACHE_EXPECTED_FILE "${RunCMake_TEST_SOURCE_DIR}/${case}-CMakeCacheRegex.txt") set(CACHE_ACTUAL_FILE "${RunCMake_TEST_BINARY_DIR}/CMakeCache.txt") if(NOT EXISTS ${CACHE_EXPECTED_FILE})   message(FATAL_ERROR "Could not find ${RunCMake_TEST_SOURCE_DIR}/${...
