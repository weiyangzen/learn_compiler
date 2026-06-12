# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/cmp0069-is-old.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: project, cmake_policy, include, check_ipo_supported. Key variables: RunCMake_TEST.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules. Sibling variants with the same stem: cmp0069-is-old-result.txt, cmp0069-is-old-stderr.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as project, cmake_policy, include, check_ipo_supported. File snapshot: project(${RunCMake_TEST} LANGUAGES C CXX) cmake_policy(SET CMP0069 OLD) include(CheckIPOSupported) check_ipo_supported()
