# Research: sources/cmake/Tests/RunCMake/CPack/tests/EXTRA_SLASH_IN_PATH/VerifyResult.cmake

File profile: CMake script; 7 lines / 342 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `message()`, `set()`. Representative data values: `${FOUND_FILE_1}`, `FILE_INFO_`, `[\t\n\r ]*`, `Relocations${whitespaces_}:${whitespaces_}/${whitespaces_}/foo`, `Unexpected relocation path in file '${FOUND_FILE_1}';`, ` file info: '${FILE_INFO_}'`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
