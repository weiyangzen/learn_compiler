# Research: sources/cmake/Tests/RunCMake/CheckSourceRuns/UnknownArgument.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CheckSourceRuns`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: include, enable_language, check_c_source_runs, check_source_runs. Key variables: SHOULD_BUILD.

## Control Flow
Execution is declarative and runs top-to-bottom. Target creation, property mutation, exported package setup, and test registration happen in sequence, with `if`/`block` branches selecting generator-, compiler-, or policy-specific paths.

## Dependencies
It depends on included helper modules from the same test family and on CMake built-in check modules. Sibling variants with the same stem: UnknownArgument-result.txt, UnknownArgument-stderr.txt.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CheckSourceRuns` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as include, enable_language, check_c_source_runs, check_source_runs. File snapshot: enable_language (C) include(CheckCSourceRuns) include(CheckSourceRuns) check_c_source_runs("int main() {return 0;}" C_SHOULD_BUILD BAD) check_source_runs(C "int main() {return 0;}" SHOULD_BUILD SRC_EXT c BAD)
