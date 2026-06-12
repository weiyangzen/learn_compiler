# Research: sources/cmake/Tests/RunCMake/CPack/tests/SOURCE_PACKAGE/VerifyResult.cmake

File profile: CMake script; 84 lines / 3392 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `execute_process()`, `file()`, `message()`, `set()`, `string()`. Representative data values: `[\t\n\r ]*`, `${CMAKE_CURRENT_BINARY_DIR}/test_rpm`, `${CMAKE_CURRENT_BINARY_DIR}/test_rpm/BUILD`, `${CMAKE_CURRENT_BINARY_DIR}/test_rpm/BUILDROOT`, `${CMAKE_CURRENT_BINARY_DIR}/test_rpm/RPMS`, `${CMAKE_CURRENT_BINARY_DIR}/test_rpm/SOURCES`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `file()`, `message()`, `set()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
