# Research: sources/cmake/Tests/RunCMake/CPack/tests/SUPPLEMENTS/VerifyResult.cmake

File profile: CMake script; 35 lines / 1474 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `execute_process()`, `message()`, `set()`, `string()`. Representative data values: `Supplements:`, `${FOUND_FILE_1}`, `libsupplemented`, `\n`, `\n  `, `${rpm_stdout_}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
RPM-oriented scenarios rely on spec parsing or generator stderr comparisons.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `message()`, `set()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
