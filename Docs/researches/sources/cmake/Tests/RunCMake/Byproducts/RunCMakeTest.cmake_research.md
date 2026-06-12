# Research: sources/cmake/Tests/RunCMake/Byproducts/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `Byproducts` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Defined helpers: `run_CleanByproducts()`, `check_files()` Primary commands: `include()`, `function()`, `set()`, `run_cmake()`, `run_cmake_command()`, `message()`, `check_files()`, `endfunction()` Named artifacts: `/files.cmake`

## Control Flow
Execution enters through helper definitions such as `run_CleanByproducts()`, `check_files()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `foreach`, `if`, `elseif`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `run_cmake()`, `run_cmake_command()`, `run_CleanByproducts()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`, `include("${RunCMake_TEST_BINARY_DIR}/files.cmake")`, `/files.cmake`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `run_cmake()`, `run_cmake_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
