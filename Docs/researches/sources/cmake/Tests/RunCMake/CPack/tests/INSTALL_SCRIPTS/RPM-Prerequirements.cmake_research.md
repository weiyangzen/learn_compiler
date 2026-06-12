# Research: sources/cmake/Tests/RunCMake/CPack/tests/INSTALL_SCRIPTS/RPM-Prerequirements.cmake

File profile: CMake script; 11 lines / 297 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper gates the enclosing scenario on external tooling or platform preconditions so unsupported environments skip cleanly instead of failing noisily.

## Important APIs/Data Structures
Key commands: `function()`, `include()`, `set()`. Included modules: `${config_file}`. Local functions/macros: `get_test_prerequirements()`. Representative data values: `.*single_debug_info`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `${config_file}`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPack` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `include()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
