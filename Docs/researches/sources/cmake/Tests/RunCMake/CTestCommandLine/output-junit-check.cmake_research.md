# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/output-junit-check.cmake

File profile: CMake script; 36 lines / 1750 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `file()`, `set()`. Representative data values: `${RunCMake_TEST_BINARY_DIR}/junit.xml`, `${junit_xml_file}`, `${junit_xml}`, `tests=\`, ` not found when expected`, `failures=\`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
The main dependency is the surrounding `CTestCommandLine` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `file()`, `set()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
