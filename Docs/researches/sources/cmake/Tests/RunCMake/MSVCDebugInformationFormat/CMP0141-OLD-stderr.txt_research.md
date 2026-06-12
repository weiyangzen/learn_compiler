# Research: sources/cmake/Tests/RunCMake/MSVCDebugInformationFormat/CMP0141-OLD-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `^CMake Warning \(deprecated\) at CMP0141-OLD\.cmake:[0-9]+ \(cmake_policy\):; The OLD behavior for policy CMP0141 will be removed from a future version; of CMake\.; The cmake-policies\(7\) manual explains that the OLD behaviors of all`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `CMP0141-OLD` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `^CMake Warning \(deprecated\) at CMP0141-OLD\.cmake:[0-9]+ \(cmake_policy\):; The OLD behavior for policy CMP0141 will be removed from a future version; of CMake\.`. File snapshot: ^CMake Warning \(deprecated\) at CMP0141-OLD\.cmake:[0-9]+ \(cmake_policy\): The OLD behavior for policy CMP0141 will be removed from a future version of CMake\.
