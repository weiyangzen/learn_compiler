# Research: sources/cmake/Tests/RunCMake/CheckCompilerFlag/CheckCompilerFlagFortran.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckCompilerFlag`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: if, endif, check_compiler_flag, message, enable_language, include, set. Key variables: CMAKE_Fortran_COMPILER_ID, SHOULD_FAIL, SHOULD_WORK.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckCompilerFlag` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as if, endif, check_compiler_flag, message, enable_language, include, set. File snapshot: enable_language (Fortran) include(CheckCompilerFlag) set(Fortran 1) # test that this is tolerated check_compiler_flag(Fortran "-_this_is_not_a_flag_" SHOULD_FAIL) if(SHOULD_FAIL)
