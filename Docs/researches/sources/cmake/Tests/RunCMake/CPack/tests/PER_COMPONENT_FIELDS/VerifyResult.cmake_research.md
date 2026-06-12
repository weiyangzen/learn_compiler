# Research: sources/cmake/Tests/RunCMake/CPack/tests/PER_COMPONENT_FIELDS/VerifyResult.cmake

File profile: CMake script; 38 lines / 1927 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `function()`, `message()`, `set()`. Local functions/macros: `checkPackageInfo_()`. Representative data values: `${FILE}`, `FILE_INFO_`, `${REGEX}`, `DEB`, `Package`, `Section`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes. Generator-conditional branches may leave some paths lightly covered on platforms where certain package tools are unavailable.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
