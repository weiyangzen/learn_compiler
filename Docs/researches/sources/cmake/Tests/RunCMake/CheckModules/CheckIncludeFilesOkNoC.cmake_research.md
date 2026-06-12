# Research: sources/cmake/Tests/RunCMake/CheckModules/CheckIncludeFilesOkNoC.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckModules`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: check_include_files, enable_language, include. Key variables: HAVE_CSTDLIB_H3, HAVE_CSTDLIB_H4.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckModules` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as check_include_files, enable_language, include. File snapshot: enable_language(CXX) include(CheckIncludeFiles) check_include_files("cstddef;cstdlib" HAVE_CSTDLIB_H3 LANGUAGE CXX) check_include_files("cstddef;cstdlib" HAVE_CSTDLIB_H4)
