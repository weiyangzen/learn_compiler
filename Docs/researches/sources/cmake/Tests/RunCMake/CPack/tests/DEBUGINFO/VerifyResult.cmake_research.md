# Research: sources/cmake/Tests/RunCMake/CPack/tests/DEBUGINFO/VerifyResult.cmake

File profile: CMake script; 19 lines / 581 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `set()`. Representative data values: `DEB`, `[\t\n\r ]*`, `[a-f0-9]+`, `-rw-r--r--`, `COMPONENT`, `${FOUND_FILE_4}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. Early returns are used to short-circuit unsupported generators or irrelevant packaging modes. Verification helpers are called after generation to inspect package metadata or output files.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables. Debian-oriented helpers are required for control-file inspection.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes. Generator-conditional branches may leave some paths lightly covered on platforms where certain package tools are unavailable.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
