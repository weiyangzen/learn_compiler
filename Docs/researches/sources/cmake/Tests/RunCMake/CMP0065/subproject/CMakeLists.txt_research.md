# Research: sources/cmake/Tests/RunCMake/CMP0065/subproject/CMakeLists.txt

## Purpose
This top-level CMake input defines the `subproject` test scenario, wiring targets, policies, or subdirectories needed for the surrounding RunCMake coverage.

## Important APIs/Data Structures
Primary commands: `cmake_minimum_required()`, `project()`, `set()`, `add_executable()`, `set_target_properties()` Named artifacts: `FooNEWGood main.c`, `FooNEWBad main.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `FooNEWGood main.c`, `FooNEWBad main.c`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `project()`, `add_executable()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
