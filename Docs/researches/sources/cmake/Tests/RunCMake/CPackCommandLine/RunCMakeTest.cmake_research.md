# Research: sources/cmake/Tests/RunCMake/CPackCommandLine/RunCMakeTest.cmake

File profile: CMake script; 43 lines / 1513 characters.
Suite context: `CPackCommandLine`. RunCMake coverage for `cpack` command-line behavior, project config resolution, and multi-config flows.

## Purpose
This script is the suite driver for `CPackCommandLine`. It sets up temporary build trees and invokes `run_cmake()` or `run_cmake_command()` for each focused scenario.

## Important APIs/Data Structures
Key commands: `file()`, `function()`, `include()`, `message()`, `run_cmake()`, `run_cmake_command()`, `set()`. Included modules: `RunCMake`. Local functions/macros: `run_MultiConfig()`, `run_cpack_test()`. Representative data values: `${RunCMake_BINARY_DIR}/NotAGenerator-build/CPackConfig.cmake`, `Test`, `1`, `${RunCMake_BINARY_DIR}/MultiConfig-build`, `Debug\;Release`, `${RunCMake_TEST_BINARY_DIR}/MultiConfig-0.1.1-*.zip`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops. The main execution path dispatches named scenarios through the RunCMake harness.

## Dependencies
Direct script dependencies include `RunCMake`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
This is the top integration point for the suite: CMake's RunCMake infrastructure loads it to enumerate scenarios, create scratch directories, and capture stdout/stderr baselines.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `function()`, `include()`, `message()`, `run_cmake()`, `run_cmake_command()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
