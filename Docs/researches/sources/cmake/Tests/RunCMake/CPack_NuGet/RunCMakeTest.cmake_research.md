# Research: sources/cmake/Tests/RunCMake/CPack_NuGet/RunCMakeTest.cmake

File profile: CMake script; 8 lines / 166 characters.
Suite context: `CPack_NuGet`. RunCMake coverage for NuGet package and symbols package generation.

## Purpose
This script is the suite driver for `CPack_NuGet`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `include()`, `set()`. Included modules: `RunCPack`. Representative data values: `$ENV{PATH}`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
Direct script dependencies include `RunCPack`.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
