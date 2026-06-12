# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/not-supported-by-compiler.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: set, project, check_ipo_supported. Key variables: RunCMake_TEST.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
Sibling variants with the same stem: not-supported-by-compiler-result.txt, not-supported-by-compiler-stderr.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as set, project, check_ipo_supported. File snapshot: project(${RunCMake_TEST} LANGUAGES C) set(_CMAKE_C_IPO_SUPPORTED_BY_CMAKE YES) set(_CMAKE_C_IPO_MAY_BE_SUPPORTED_BY_COMPILER NO) check_ipo_supported()
