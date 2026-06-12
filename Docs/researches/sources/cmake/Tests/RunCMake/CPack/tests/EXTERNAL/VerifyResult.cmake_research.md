# Research: sources/cmake/Tests/RunCMake/CPack/tests/EXTERNAL/VerifyResult.cmake

File profile: CMake script; 3 lines / 167 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Representative data values: `^(none|good(_multi)?|invalid_good)`, `${src_dir}/tests/EXTERNAL/expected-json-1.0.txt`, `${FOUND_FILE_1}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CPack` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
The signal is whether CMake can configure or execute the script and preserve the encoded expectations.
