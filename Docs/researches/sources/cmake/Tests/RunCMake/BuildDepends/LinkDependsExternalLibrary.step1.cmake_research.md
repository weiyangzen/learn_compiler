# Research: sources/cmake/Tests/RunCMake/BuildDepends/LinkDependsExternalLibrary.step1.cmake

## Purpose
This step script mutates the `LinkDependsExternalLibrary` test state between incremental builds so dependency scanning or regeneration behavior can be observed.

## Important APIs/Data Structures
Primary commands: `file()`, `__declspec()` Named artifacts: `/external.c`

## Control Flow
The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/external.c`, the external `RunCMake` test harness module.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
The signal is mostly indirect: successful configuration or the downstream build outcome tells the harness whether this script behaved as intended.
