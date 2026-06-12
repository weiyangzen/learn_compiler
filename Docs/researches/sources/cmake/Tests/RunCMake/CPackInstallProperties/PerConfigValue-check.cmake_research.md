# Research: sources/cmake/Tests/RunCMake/CPackInstallProperties/PerConfigValue-check.cmake

File profile: CMake script; 13 lines / 393 characters.
Suite context: `CPackInstallProperties`. RunCMake coverage for install-time CPack property propagation and generator-expression expansion.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `file()`, `include()`, `message()`. Included modules: `${RunCMake_SOURCE_DIR}/check.cmake`, `${INFO_FILE}`, `${RunCMake_TEST_BINARY_DIR}/CPackProperties.cmake`. Representative data values: `missing expected info files`, `config.cpp`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops.

## Dependencies
Direct script dependencies include `${RunCMake_SOURCE_DIR}/check.cmake`, `${INFO_FILE}`, `${RunCMake_TEST_BINARY_DIR}/CPackProperties.cmake`.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `include()`, `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
