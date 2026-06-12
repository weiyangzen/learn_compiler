# Research: sources/cmake/Tests/RunCMake/BuildDepends/check.cmake

## Purpose
This checker script validates post-build state by comparing generated artifacts, timestamps, or recorded variables against the test expectation.

## Important APIs/Data Structures
Primary commands: `if()`, `include()`, `return()`, `endif()`, `foreach()`, `execute_process()`, `string()`, `endforeach()` Named artifacts: `/check-debug.cmake`

## Control Flow
Branching is driven by CMake conditionals like `if`, `foreach`, `elseif`, `else`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `execute_process()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(${RunCMake_TEST_BINARY_DIR}/check-debug.cmake)`, `/check-debug.cmake`, the external `RunCMake` test harness module.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
