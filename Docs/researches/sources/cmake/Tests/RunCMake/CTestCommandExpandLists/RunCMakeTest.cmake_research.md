# Research: sources/cmake/Tests/RunCMake/CTestCommandExpandLists/RunCMakeTest.cmake

File profile: CMake script; 5 lines / 125 characters.
Suite context: `CTestCommandExpandLists`. RunCMake coverage for `COMMAND_EXPAND_LISTS` behavior in `add_test()`.

## Purpose
This script is the suite driver for `CTestCommandExpandLists`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `include()`, `run_cmake()`. Included modules: `RunCTest`.

## Control Flow
The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCTest`. It depends on an available `ctest` executable and the RunCMake helper modules.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `run_cmake()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
