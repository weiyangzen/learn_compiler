# Research: sources/cmake/Tests/RunCMake/CTestCoverage/RunCMakeTest.cmake

File profile: CMake script; 15 lines / 615 characters.
Suite context: `CTestCoverage`. RunCMake coverage for CTest coverage collection with compiler-specific tooling.

## Purpose
This script is the suite driver for `CTestCoverage`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `include()`, `run_cmake()`, `run_cmake_command()`, `set()`. Included modules: `RunCMake`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`. It depends on an available `ctest` executable and the RunCMake helper modules.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `run_cmake()`, `run_cmake_command()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
