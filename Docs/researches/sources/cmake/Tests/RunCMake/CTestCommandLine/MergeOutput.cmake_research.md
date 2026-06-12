# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/MergeOutput.cmake

File profile: CMake script; 4 lines / 101 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This CMake script exists as either a scenario driver, a verification helper, or a generated-output checker for the surrounding RunCMake test case.

## Important APIs/Data Structures
Key commands: `message()`. Representative data values: `Output on stdout`, `Output on stderr`.

## Control Flow
It iterates over components or expected files with `foreach()` loops.

## Dependencies
The main dependency is the surrounding `CTestCommandLine` RunCMake harness and the generated files it points this script at.

## Integration Points
It integrates through the `CTestCommandLine` test harness, which references this file by path and treats its contents as part of the expected scenario contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `message()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
