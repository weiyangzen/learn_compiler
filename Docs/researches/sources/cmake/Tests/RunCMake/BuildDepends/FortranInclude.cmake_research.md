# Research: sources/cmake/Tests/RunCMake/BuildDepends/FortranInclude.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `enable_language, if, string` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `if()`, `string()`, `endif()`, `set()`, `add_executable()`, `set_property()`, `target_include_directories()` Named artifacts: `/preprocess.in`, `/no_preprocess.in`

## Control Flow
Branching is driven by CMake conditionals like `if`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `/preprocess.in`, `/no_preprocess.in`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that the file is narrowly scoped, but its value depends on neighboring harness logic staying aligned with the encoded expectation.

## Test/Build Signals
Test/build signals come from `enable_language()`, `add_executable()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
