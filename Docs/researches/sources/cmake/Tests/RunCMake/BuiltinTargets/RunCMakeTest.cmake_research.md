# Research: sources/cmake/Tests/RunCMake/BuiltinTargets/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `BuiltinTargets` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Defined helpers: `run_BuiltinTarget()` Primary commands: `include()`, `if()`, `set()`, `else()`, `endif()`, `function()`, `run_cmake()`, `run_cmake_command()`

## Control Flow
Execution enters through helper definitions such as `run_BuiltinTarget()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, `else`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `run_cmake()`, `run_cmake_command()`, `run_BuiltinTarget()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that generator-specific branches can diverge as backends evolve; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `run_cmake()`, `run_cmake_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
