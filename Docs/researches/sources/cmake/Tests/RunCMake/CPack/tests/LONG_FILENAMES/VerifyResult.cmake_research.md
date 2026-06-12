# Research: sources/cmake/Tests/RunCMake/CPack/tests/LONG_FILENAMES/VerifyResult.cmake

File profile: CMake script; 26 lines / 1194 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `execute_process()`, `file()`, `message()`, `set()`. Representative data values: `${CMAKE_CURRENT_BINARY_DIR}/root_dir`, `${CMAKE_CURRENT_BINARY_DIR}/root_dir/admindir`, `${CMAKE_CURRENT_BINARY_DIR}/root_dir/admindir/updates`, `${CMAKE_CURRENT_BINARY_DIR}/root_dir/admindir/info`, `${CMAKE_CURRENT_BINARY_DIR}/root_dir/admindir/available`, `${CMAKE_CURRENT_BINARY_DIR}/root_dir/admindir/status`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `file()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
