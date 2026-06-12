# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/show-only_json-v1-check.cmake

File profile: CMake script; 1 lines / 31 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
The file is mostly declarative; its important data is the variable assignments and literal expectations encoded directly in the script.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CTestCommandLine` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
The signal is whether CMake can configure or execute the script and preserve the encoded expectations.
