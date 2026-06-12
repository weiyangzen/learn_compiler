# Research: sources/cmake/Tests/RunCMake/BundleUtilities/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `BundleUtilities` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Primary commands: `include()`, `run_cmake()`, `run_cmake_command()` Named artifacts: `/CMP0080-COMMAND.cmake`, `/ExecutableScripts.cmake`

## Control Flow
The active steps are mostly side effects from `run_cmake()`, `run_cmake_command()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`, `/CMP0080-COMMAND.cmake`, `/ExecutableScripts.cmake`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `run_cmake()`, `run_cmake_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
