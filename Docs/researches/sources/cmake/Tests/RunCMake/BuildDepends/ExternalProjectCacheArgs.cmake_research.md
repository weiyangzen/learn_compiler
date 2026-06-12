# Research: sources/cmake/Tests/RunCMake/BuildDepends/ExternalProjectCacheArgs.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `include, include, ExternalProject_add` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `include()`, `ExternalProject_add()`, `set()`, `_ep_replace_location_tags()`, `file()` Named artifacts: `/data.cmake`, `/CMakeCache.txt`

## Control Flow
The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include("${CMAKE_CURRENT_BINARY_DIR}/data.cmake")`, `include(ExternalProject)`, `/data.cmake`, `/CMakeCache.txt`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
