# Research: sources/cmake/Tests/RunCMake/CMP0116/check.cmake

## Purpose
This checker script validates post-build state by comparing generated artifacts, timestamps, or recorded variables against the test expectation.

## Important APIs/Data Structures
Defined helpers: `check_exists()`, `check_not_exists()` Primary commands: `function()`, `if()`, `string()`, `endif()`, `set()`, `endfunction()`, `check_not_exists()` Named artifacts: `/topstamp.txt`, `/Subdirectory/substamp.txt`

## Control Flow
Execution enters through helper definitions such as `check_exists()`, `check_not_exists()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior.

## Dependencies
Dependencies visible in the file include `/topstamp.txt`, `/Subdirectory/substamp.txt`, the external `RunCMake` test harness module.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
