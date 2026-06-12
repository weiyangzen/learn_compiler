# Research: sources/cmake/Tests/RunCMake/CPack/tests/MULTIARCH/VerifyResult.cmake

File profile: CMake script; 5 lines / 242 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `fail`, `Multi-Arch: ${RunCMake_SUBTEST_SUFFIX}`, `-rw-r--r--`, `${FOUND_FILE_1}`, `MULTIARCH`, `control`.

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
