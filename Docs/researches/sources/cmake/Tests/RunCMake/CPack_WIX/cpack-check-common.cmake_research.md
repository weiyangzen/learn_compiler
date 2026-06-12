# Research: sources/cmake/Tests/RunCMake/CPack_WIX/cpack-check-common.cmake

File profile: CMake script; 6 lines / 352 characters.
Suite context: `CPack_WIX`. RunCMake coverage for WiX installer generation, per-user mode, and version-specific output.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `file()`, `set()`, `string()`. Representative data values: `${RunCMake_TEST_BINARY_DIR}`, `${RunCMake_TEST_BINARY_DIR}/_CPack_Packages/*/WIX/wix.log`, `${RunCMake_TEST_BINARY_DIR}/${wix_log_file}`, `\n`, `\n wix-log> `, ` wix-log> ${wix_log}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack_WIX` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CPack_WIX` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `set()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
