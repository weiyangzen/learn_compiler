# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/ScheduleRandomSeed1-check.cmake

File profile: CMake script; 2 lines / 172 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This helper validates generated output after the main scenario runs. It usually inspects package metadata, command output, or extracted files and turns mismatches into hard test failures.

## Important APIs/Data Structures
Key commands: `set_property()`, `string()`. Representative data values: `Start [1-5]`, `${actual_stdout}`, `${ScheduleRandomSeed1_ORDER}`.

## Control Flow
The script is mostly linear: set variables, register expectations, and let the harness consume them.

## Dependencies
The main dependency is the surrounding `CTestCommandLine` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates after package creation or command execution, reading files selected by the harness and converting content mismatches into test failures.

## Risks
Verification logic can become too strict about formatting details and fail on benign upstream output changes.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `set_property()`, `string()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
