# Research: sources/cmake/Tests/RunCMake/CMP0022/dep3/CMakeLists.txt

## Purpose
This top-level CMake input defines the `dep3` test scenario, wiring targets, policies, or subdirectories needed for the surrounding RunCMake coverage.

## Important APIs/Data Structures
Primary commands: `link_libraries()`, `add_library()`, `target_link_libraries()` Named artifacts: `dep3 ../empty_vs6_3.c`

## Control Flow
Control flow is linear: CMake evaluates the statements in order and records the resulting test fixture or target graph.

## Dependencies
Dependencies visible in the file include `dep3 ../empty_vs6_3.c`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `add_library()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
