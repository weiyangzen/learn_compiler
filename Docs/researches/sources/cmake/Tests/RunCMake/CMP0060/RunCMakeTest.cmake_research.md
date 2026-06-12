# Research: sources/cmake/Tests/RunCMake/CMP0060/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `CMP0060` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Defined helpers: `run_cmake_CMP0060()` Primary commands: `include()`, `function()`, `set()`, `file()`, `run_cmake()`, `run_cmake_command()`, `endfunction()`, `run_cmake_CMP0060()`

## Control Flow
Execution enters through helper definitions such as `run_cmake_CMP0060()` and then follows the file-level statements that call them. The active steps are mostly side effects from `file()`, `run_cmake()`, `run_cmake_command()`, `run_cmake_CMP0060()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `run_cmake()`, `run_cmake_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
