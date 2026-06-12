# Research: sources/cmake/Tests/RunCMake/CPack_WIX/RunCMakeTest.cmake

File profile: CMake script; 31 lines / 934 characters.
Suite context: `CPack_WIX`. RunCMake coverage for WiX installer generation, per-user mode, and version-specific output.

## Purpose
This script is the suite driver for `CPack_WIX`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `function()`, `include()`, `set()`. Included modules: `RunCPack`. Local functions/macros: `run_cpack_wix()`, `run_cpack_wix_peruser()`. Representative data values: `$ENV{PATH}`, `${CMake_TEST_CPACK_WIX3};${env_PATH}`, `${CMake_TEST_CPACK_WIX4};${env_PATH}`, `${CMake_TEST_CPACK_WIX4}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `RunCPack`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `include()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
