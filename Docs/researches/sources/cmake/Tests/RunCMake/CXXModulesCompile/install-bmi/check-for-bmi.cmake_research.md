# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi/check-for-bmi.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `install-bmi`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: include, report_dirs, check_for_bmi. Key variables: CMAKE_CURRENT_LIST_DIR.

## Control Flow
Control flow is assertion-driven. The script reads generated artifacts, applies conditional branches for configuration or generator differences, and appends to `RunCMake_TEST_FAILED` or raises a fatal error when an observed file layout does not match the expectation.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi/cxx-modules-find-bmi.cmake, /../cxx-modules-find-bmi.cmake. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as include, report_dirs, check_for_bmi. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi/cxx-modules-find-bmi.cmake, /../cxx-modules-find-bmi.cmake. File snapshot: include("${CMAKE_CURRENT_LIST_DIR}/../cxx-modules-find-bmi.cmake") report_dirs("${prefix}" "${destination}") check_for_bmi("${prefix}" "${destination}" importable)
