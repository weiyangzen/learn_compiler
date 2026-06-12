# Research: sources/cmake/Tests/RunCMake/CPack/tests/DMG_SLA_FILE/VerifyResult.cmake

File profile: CMake script; 22 lines / 941 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `execute_process()`, `message()`, `set()`, `string()`. Representative data values: `${bin_dir}/${FOUND_FILE_1}`, `${dmg}`, `\n`, `\n  `, `  ${err}`, `Running 'hdiutil udifderez -xml' on\n  ${dmg}\nfailed with:\n${err}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks. It iterates over components or expected files with `foreach()` loops.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `message()`, `set()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
