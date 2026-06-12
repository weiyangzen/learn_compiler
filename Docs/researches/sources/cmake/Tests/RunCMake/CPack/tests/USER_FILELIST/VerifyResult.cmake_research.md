# Research: sources/cmake/Tests/RunCMake/CPack/tests/USER_FILELIST/VerifyResult.cmake

File profile: CMake script; 12 lines / 547 characters.
Suite context: `CPack`. RunCMake coverage for CPack package generators, per-generator metadata, and archive verification helpers.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `execute_process()`, `message()`, `set()`, `string()`. Representative data values: `${CPACK_TEMPORARY_DIRECTORY}`, `\n`, `;`, `${DOC_FILES_}`, `/usr/one/foo.txt;/usr/one/two/bar.txt;/usr/three/baz.txt`, `${DOC_FILES_WANTED_}`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
It depends on the CPack test harness to predefine generator and packaging variables.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `execute_process()`, `message()`, `set()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
