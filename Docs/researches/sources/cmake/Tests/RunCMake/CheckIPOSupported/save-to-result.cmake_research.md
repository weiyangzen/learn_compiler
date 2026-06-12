# Research: sources/cmake/Tests/RunCMake/CheckIPOSupported/save-to-result.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckIPOSupported`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: string, if, message, endif, project, check_ipo_supported, elseif, else. Key variables: RunCMake_TEST.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on the surrounding RunCMake directory structure, the selected generator, and any compilers or tools enabled by the scenario.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckIPOSupported` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as string, if, message, endif, project, check_ipo_supported, elseif, else. File snapshot: project(${RunCMake_TEST} LANGUAGES C) check_ipo_supported(RESULT result OUTPUT output) string(COMPARE EQUAL "${result}" "" is_empty) if(is_empty)   message(FATAL_ERROR "Result variable is empty")
