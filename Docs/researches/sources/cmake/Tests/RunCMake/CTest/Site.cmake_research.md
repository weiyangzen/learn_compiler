# Research: sources/cmake/Tests/RunCMake/CTest/Site.cmake

File profile: CMake script; 5 lines / 156 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `include()`, `message()`. Included modules: `CTest`. Representative data values: `${site}`, `${SITE}`, `SITE is not a cache entry`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `CTest`.

## Integration Points
It integrates through the `CTest` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
