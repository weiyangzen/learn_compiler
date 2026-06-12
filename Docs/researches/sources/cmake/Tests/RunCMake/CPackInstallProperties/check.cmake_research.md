# Research: sources/cmake/Tests/RunCMake/CPackInstallProperties/check.cmake

File profile: CMake script; 12 lines / 500 characters.
Suite context: `CPackInstallProperties`. RunCMake coverage for install-time CPack property propagation and generator-expression expansion.

## Purpose
This script is a shared post-run validator. It loads generated files or command results and asserts that key variables or outputs match the scenario's contract.

## Important APIs/Data Structures
Key commands: `function()`, `include()`, `message()`, `set()`. Included modules: `${RunCMake_TEST_BINARY_DIR}/CPackProperties.cmake`, `${RunCMake_TEST_BINARY_DIR}/runtest_info.cmake OPTIONAL`. Local functions/macros: `test_property()`. Representative data values: `${FILE}`, `${NAME}`, `${ACTUAL_VALUE}`, `${EXPECTED_VALUE}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `${RunCMake_TEST_BINARY_DIR}/CPackProperties.cmake`, `${RunCMake_TEST_BINARY_DIR}/runtest_info.cmake OPTIONAL`. It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates through the `CPackInstallProperties` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `include()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
