# Research: sources/cmake/Tests/RunCMake/CheckLinkerFlag/CheckLinkerFlag.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckLinkerFlag`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: check_linker_flag, if, message, endif, enable_language, include. Key variables: CHECK_LANGUAGE.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckLinkerFlag` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as check_linker_flag, if, message, endif, enable_language, include. File snapshot: enable_language (${CHECK_LANGUAGE}) include(CheckLinkerFlag) check_linker_flag(${CHECK_LANGUAGE} "LINKER:-L,/dir" VALID_LINKER_FLAG) if(NOT VALID_LINKER_FLAG)   message(SEND_ERROR "Test fail for valid linker flag.")
