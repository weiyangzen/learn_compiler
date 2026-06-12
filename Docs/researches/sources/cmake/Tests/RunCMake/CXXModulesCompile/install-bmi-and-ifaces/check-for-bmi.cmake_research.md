# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi-and-ifaces/check-for-bmi.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `install-bmi-and-ifaces`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: report_dirs, include, check_for_bmi, check_for_interface. Key variables: CMAKE_CURRENT_LIST_DIR.

## Control Flow
Control flow is assertion-driven. The script reads generated artifacts, applies conditional branches for configuration or generator differences, and appends to `RunCMake_TEST_FAILED` or raises a fatal error when an observed file layout does not match the expectation.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi-and-ifaces/cxx-modules-find-bmi.cmake, /../cxx-modules-find-bmi.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi-and-ifaces/importable.cxx. Included helper scripts and package fragments provide most shared behavior.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi-and-ifaces` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
assertions are wording- and path-sensitive, so harmless output churn can break the test.

## Test/Build Signals
Build/test signals come from commands such as report_dirs, include, check_for_bmi, check_for_interface. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi-and-ifaces/cxx-modules-find-bmi.cmake, /../cxx-modules-find-bmi.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/install-bmi-and-ifaces/importable.cxx. File snapshot: include("${CMAKE_CURRENT_LIST_DIR}/../cxx-modules-find-bmi.cmake") report_dirs("${prefix}" "${bmi_destination}") check_for_bmi("${prefix}" "${bmi_destination}" importable) report_dirs("${prefix}" "${fs_destination}") check_for_interface("${prefix}" "${fs_de...
