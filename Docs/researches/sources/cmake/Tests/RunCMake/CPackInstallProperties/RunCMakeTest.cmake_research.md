# Research: sources/cmake/Tests/RunCMake/CPackInstallProperties/RunCMakeTest.cmake

File profile: CMake script; 9 lines / 173 characters.
Suite context: `CPackInstallProperties`. RunCMake coverage for install-time CPack property propagation and generator-expression expansion.

## Purpose
This script is the suite driver for `CPackInstallProperties`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `include()`, `run_cmake()`. Included modules: `RunCMake`.

## Control Flow
The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `run_cmake()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
