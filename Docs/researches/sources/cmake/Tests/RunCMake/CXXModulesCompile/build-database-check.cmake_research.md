# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/build-database-check.cmake

## Purpose
File facts: extension `.cmake`, 88 lines, 3060 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile`.
- Acts as a post-run assertion script that validates generated output against expected conditions for this case.

## Important APIs/Data Structures
- Local functions/macros: check_build_database.
- Core CMake commands observed: include, function, if, list, expected, set, endif, return, detected, elseif.
- Important variables flowing through the file: CMAKE_CURRENT_LIST_DIR, RunCMake_TEST_BINARY_DIR, fname, RunCMake_TEST_FAILED, component, CMAKE_CURRENT_FUNCTION_LIST_DIR, expect_basename, suffix, expected_file, actual.

## Control Flow
- Defines helper functions first and then expects callers in the same directory-local subset to invoke them in scenario scripts.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Includes subset-local or harness modules via "${CMAKE_CURRENT_LIST_DIR}/check-json.cmake".
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModules/check-json.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/check-json.cmake.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- Failure is usually surfaced by appending to `RunCMake_TEST_FAILED`, making this file part of the assertion layer rather than the scenario setup layer.
