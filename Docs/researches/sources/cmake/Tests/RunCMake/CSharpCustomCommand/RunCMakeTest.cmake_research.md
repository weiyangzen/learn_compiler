# Research: sources/cmake/Tests/RunCMake/CSharpCustomCommand/RunCMakeTest.cmake

File profile: CMake script; 42 lines / 1684 characters.
Suite context: `CSharpCustomCommand`. RunCMake coverage for custom commands and outputs in C# targets.

## Purpose
This script is the suite driver for `CSharpCustomCommand`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `file()`, `function()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`. Included modules: `RunCMake`. Local functions/macros: `run_TargetWithCommand()`. Representative data values: `${RunCMake_TEST_BINARY_DIR}`, `test.cs`, `${CMAKE_CURRENT_LIST_DIR}/${srcName}.in`, `${RunCMake_TEST_BINARY_DIR}/${srcName}.in`, `${RunCMake_TEST_BINARY_DIR}/${srcName}`, `Generating ${srcName}`.

## Control Flow
The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `function()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
