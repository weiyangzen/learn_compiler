# Research: sources/cmake/Tests/RunCMake/CPack_AppImage/RunCMakeTest.cmake

File profile: CMake script; 9 lines / 294 characters.
Suite context: `CPack_AppImage`. RunCMake coverage for AppImage generator invocation and resulting package checks.

## Purpose
This script is the suite driver for `CPack_AppImage`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `include()`, `set()`. Included modules: `RunCPack`. Representative data values: `-DCPACK_APPIMAGE_RUNTIME_FILE=${CMake_TEST_CPACK_APPIMAGE_RUNTIME_FILE}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `RunCPack`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
