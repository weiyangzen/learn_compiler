# Research: sources/cmake/Tests/RunCMake/CTest/TestfileErrors.cmake

File profile: CMake script; 3 lines / 194 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `add_test()`, `include()`, `set_property()`. Included modules: `CTest`. Representative data values: `unreachable`, `${CMAKE_CURRENT_SOURCE_DIR}/TestfileErrors-Script.cmake`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `CTest`.

## Integration Points
It integrates through the `CTest` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `add_test()`, `include()`, `set_property()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
