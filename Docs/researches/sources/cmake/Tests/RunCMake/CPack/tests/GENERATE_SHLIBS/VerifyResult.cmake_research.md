# Research: sources/cmake/Tests/RunCMake/CPack/tests/GENERATE_SHLIBS/VerifyResult.cmake

File profile: CMake script; 9 lines / 425 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `soversion_not_zero`, `^libtest_lib 0\\.8 generate_shlibs \\(\\= 0\\.1\\.1\\)\n$`, `^libtest_lib 0 generate_shlibs \\(\\= 0\\.1\\.1\\)\n$`, `-rw-r--r--`, `${FOUND_FILE_1}`, `shlibs`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. Verification helpers are called after generation to inspect package metadata or output files.

## Dependencies
Debian-oriented helpers are required for control-file inspection.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
