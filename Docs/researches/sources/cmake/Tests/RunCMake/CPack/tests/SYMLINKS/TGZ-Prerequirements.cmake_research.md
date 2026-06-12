# Research: sources/cmake/Tests/RunCMake/CPack/tests/SYMLINKS/TGZ-Prerequirements.cmake

File profile: CMake script; 5 lines / 180 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper gates the enclosing scenario on external tooling or platform preconditions so unsupported environments skip cleanly instead of failing noisily.

## Important APIs/Data Structures
Key commands: `function()`, `set()`. Local functions/macros: `get_test_prerequirements()`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CPack` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
