# Research: sources/cmake/Tests/RunCMake/BuildDepends/LinkDependsCheck.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, file, set` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `file()`, `set()` Named artifacts: `/LinkDependsUseLinker.cmake`

## Control Flow
The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/LinkDependsUseLinker.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `enable_language()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
