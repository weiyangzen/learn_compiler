# Research: sources/cmake/Tests/RunCMake/CPack/tests/EXTERNAL/create_package.cmake

File profile: CMake script; 39 lines / 1325 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `function()`, `message()`, `set()`. Local functions/macros: `expect_variable()`, `expect_file()`. Representative data values: `This script could run an external packaging tool`, `CPACK`, `CMAKE_ROLE property is \`, `, should be \`, `${VAR} is unexpectedly not set`, `${FILE}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPack` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
