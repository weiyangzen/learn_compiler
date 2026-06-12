# Research: sources/cmake/Tests/RunCMake/CMP0115/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `CMP0115` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Defined helpers: `run_cmp0115()` Primary commands: `include()`, `function()`, `if()`, `set()`, `endif()`, `run_cmake()`, `endfunction()`, `run_cmp0115()`

## Control Flow
Execution enters through helper definitions such as `run_cmp0115()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `run_cmake()`, `run_cmp0115()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `run_cmake()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
