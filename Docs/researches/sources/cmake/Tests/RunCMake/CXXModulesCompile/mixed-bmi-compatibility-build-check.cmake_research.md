# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/mixed-bmi-compatibility-build-check.cmake

## Purpose
This CMake file defines one slice of the `RunCMake` test harness for `CXXModulesCompile`. It configures a scenario, exercises a targeted CMake behavior, and relies on the shared test infrastructure to decide whether the observed configure/build/install output matches expectations.

## Important APIs/Data Structures
Primary commands: set, list, if, endif, continue, string, else, foreach, file, cmake_path. Key variables: RunCMake_GENERATOR_IS_MULTI_CONFIG, RunCMake_TEST_BINARY_DIR, RunCMake_TEST_CONFIG, RunCMake_TEST_FAILED, config_dir, linked_dirs, linked_dirs_len.

## Control Flow
Control flow is assertion-driven. The script reads generated artifacts, applies conditional branches for configuration or generator differences, and appends to `RunCMake_TEST_FAILED` or raises a fatal error when an observed file layout does not match the expectation.

## Dependencies
Referenced companion files: sources/cmake/Tests/RunCMake/CXXModulesCompile/${consumer}.dir, sources/cmake/Tests/RunCMake/CXXModulesCompile/${RunCMake_TEST_BINARY_DIR}/CMakeFiles/${output_dir}/CXXDependInfo.json, sources/cmake/Tests/RunCMake/CXXModulesCompile/${linked_dir}/*.bmi, /CXXDependInfo.json, sources/cmake/Tests/RunCMake/CXXModulesCompile/Could not find CXXDependInfo.json.

## Integration Points
This file integrates with the `sources/cmake/Tests/RunCMake/CXXModulesCompile` test family. Depending on role, it either drives a scenario, checks generated artifacts, or defines the package/target graph that sibling source files and golden outputs exercise.

## Risks
Multi-config versus single-config path handling is a likely regression surface.

## Test/Build Signals
Build/test signals come from commands such as set, list, if, endif, continue, string, else, foreach. Companion artifacts mentioned in-file include sources/cmake/Tests/RunCMake/CXXModulesCompile/${consumer}.dir, sources/cmake/Tests/RunCMake/CXXModulesCompile/${RunCMake_TEST_BINARY_DIR}/CMakeFiles/${output_dir}/CXXDependInfo.json, sources/cmake/Tests/RunCMake/CXXModulesCompile/${linked_dir}/*.bmi, /CXXDependInfo.json, sources/cmake/Tests/RunCMake/CXXModulesCompile/Could not find CXXDependInfo.json. File snapshot: # Verify the build system generated a synthetic target/BMI for each unique importer set(expected_consumers consumer20 consumer23) set(linked_dir_keys "") set(linked_dir_names "") if (DEFINED RunCMake_TEST_CONFIG)
