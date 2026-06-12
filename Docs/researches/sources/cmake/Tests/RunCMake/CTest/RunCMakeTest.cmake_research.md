# Research: sources/cmake/Tests/RunCMake/CTest/RunCMakeTest.cmake

File profile: CMake script; 48 lines / 1625 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This script is the suite driver for `CTest`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `function()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`. Included modules: `RunCMake`. Local functions/macros: `run_CMakeCTestArguments()`, `run_TestfileErrors()`, `run_SingleConfig()`. Representative data values: `-DCMAKE_CTEST_ARGUMENTS=--quiet\\;--output-log\\;output-log.txt`, `Make|Ninja`, `test`, `RUN_TESTS`, `${test}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`. It depends on an available `ctest` executable and the RunCMake helper modules.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
