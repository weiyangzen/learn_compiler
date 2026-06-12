# Research: sources/cmake/Tests/RunCMake/CMP0116/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `CMP0116` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Defined helpers: `run_cmp0116()` Primary commands: `include()`, `function()`, `if()`, `set()`, `else()`, `endif()`, `list()`, `run_cmake()` Named artifacts: `RunCMake-check-file check.cmake`, `/topdep.txt`, `/Subdirectory/subdep.txt`, `/topstamp.txt`, `/Subdirectory/substamp.txt`

## Control Flow
Execution enters through helper definitions such as `run_cmp0116()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, `else`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `run_cmake()`, `file()`, `run_cmake_command()`, `execute_process()`, `run_cmp0116()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`, `RunCMake-check-file check.cmake`, `/topdep.txt`, `/Subdirectory/subdep.txt`, `/topstamp.txt`, `/Subdirectory/substamp.txt`, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that timestamp or filesystem-resolution sensitivity can make the test flaky on slow or coarse-grained filesystems; policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
Test/build signals come from `run_cmake()`, `run_cmake_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
