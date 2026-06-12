# Research: sources/cmake/Tests/RunCMake/Instrumentation/cmake-command-custom-content-bad-type-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Error at [^; ]*:1 \(cmake_instrumentation\):; cmake_instrumentation got an invalid type for CUSTOM_CONTENT: INVALID; Call Stack \(most recent call first\):`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `cmake-command-custom-content-bad-type` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Error at [^; ]*:1 \(cmake_instrumentation\):; cmake_instrumentation got an invalid type for CUSTOM_CONTENT: INVALID`. File snapshot: CMake Error at [^ ]*:1 \(cmake_instrumentation\): cmake_instrumentation got an invalid type for CUSTOM_CONTENT: INVALID
