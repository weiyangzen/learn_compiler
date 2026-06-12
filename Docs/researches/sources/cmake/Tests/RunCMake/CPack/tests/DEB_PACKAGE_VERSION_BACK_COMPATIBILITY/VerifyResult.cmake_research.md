# Research: sources/cmake/Tests/RunCMake/CPack/tests/DEB_PACKAGE_VERSION_BACK_COMPATIBILITY/VerifyResult.cmake

File profile: CMake script; 11 lines / 433 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `function()`, `message()`, `set()`. Local functions/macros: `checkPackageInfo_()`. Representative data values: `${FILE}`, `FILE_INFO_`, `${REGEX}`, `[\t\n\r ]*`, `version`, `${FOUND_FILE_1}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `function()`, `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
