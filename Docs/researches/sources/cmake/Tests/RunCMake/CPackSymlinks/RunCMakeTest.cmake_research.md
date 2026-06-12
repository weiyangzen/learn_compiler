# Research: sources/cmake/Tests/RunCMake/CPackSymlinks/RunCMakeTest.cmake

File profile: CMake script; 21 lines / 771 characters.
Suite context: `CPackSymlinks`. RunCMake coverage for source symlink handling in CPack source archives.

## Purpose
This script is the suite driver for `CPackSymlinks`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `file()`, `function()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`. Included modules: `RunCMake`. Local functions/macros: `run_cpack_symlink_test()`. Representative data values: `${RunCMake_BINARY_DIR}/SrcSymlinks-build`, `${RunCMake_BINARY_DIR}/SrcSymlinks`, `${RunCMake_TEST_BINARY_DIR}`, `${RunCMake_TEST_SOURCE_DIR}`.

## Control Flow
The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `function()`, `include()`, `run_cmake()`, `run_cmake_command()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
