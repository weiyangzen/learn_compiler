# Research: sources/cmake/Tests/RunCMake/CPackConfig/check.cmake

File profile: CMake script; 10 lines / 403 characters.
Suite context: `CPackConfig`. RunCMake coverage for generated `CPackConfig.cmake` content, policy interactions, and value escaping.

## Purpose
This script is a shared post-run validator. It loads generated files or command results and asserts that key variables or outputs match the scenario's contract.

## Important APIs/Data Structures
Key commands: `function()`, `include()`, `message()`. Included modules: `${RunCMake_TEST_BINARY_DIR}/CPackConfig.cmake`, `${RunCMake_TEST_BINARY_DIR}/CPackSourceConfig.cmake`. Local functions/macros: `test_variable()`. Representative data values: `${${NAME}}`, `${EXPECTED_VALUE}`, `${NAME}: variable mismatch; expected [${EXPECTED_VALUE}] actual [${${NAME}}]`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `${RunCMake_TEST_BINARY_DIR}/CPackConfig.cmake`, `${RunCMake_TEST_BINARY_DIR}/CPackSourceConfig.cmake`.

## Integration Points
It integrates through the `CPackConfig` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `include()`, `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
