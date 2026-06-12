# Research: sources/cmake/Tests/RunCMake/CTest/NotOn-check.cmake

File profile: CMake script; 8 lines / 312 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `file()`, `set()`. Representative data values: `${RunCMake_TEST_BINARY_DIR}/CTestTestfile.cmake`, `${f}`, `File does not exist:\n  ${f}`, `${content}`, `^# Created manually`, `File:\n  ${f}\nhas unexpected content:\n  ${content}`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CTest` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
