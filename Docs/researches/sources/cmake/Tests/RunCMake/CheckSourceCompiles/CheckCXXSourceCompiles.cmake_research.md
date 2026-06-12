# Research: sources/cmake/Tests/RunCMake/CheckSourceCompiles/CheckCXXSourceCompiles.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckSourceCompiles`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: if, message, endif, check_cxx_source_compiles, enable_language, include, set, CHECK_CXX_SOURCE_COMPILES. Key variables: SHOULD_BUILD, SHOULD_BUILD_COMPLEX, SHOULD_FAIL.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckSourceCompiles` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as if, message, endif, check_cxx_source_compiles, enable_language, include, set, CHECK_CXX_SOURCE_COMPILES. File snapshot: enable_language (CXX) include(CheckCXXSourceCompiles) set(CXX 1) # test that this is tolerated check_cxx_source_compiles("I don't build" SHOULD_FAIL) if(SHOULD_FAIL)
