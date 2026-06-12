# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/exp-builddb-target-cmake_build_database/CXX-check.cmake

## Purpose
File facts: extension `.cmake`, 21 lines, 1220 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile/exp-builddb-target-cmake_build_database`.
- Acts as a post-run assertion script that validates generated output against expected conditions for this case.

## Important APIs/Data Structures
- Core CMake commands observed: include, check_build_database, if, else, endif, string.
- Important variables flowing through the file: CMAKE_CURRENT_LIST_DIR, RunCMake_TEST_FAILED.

## Control Flow
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Includes subset-local or harness modules via "${CMAKE_CURRENT_LIST_DIR}/../build-database-check.cmake".
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModulesCompile/build-database-check.cmake.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.

## Test/Build Signals
- Failure is usually surfaced by appending to `RunCMake_TEST_FAILED`, making this file part of the assertion layer rather than the scenario setup layer.
