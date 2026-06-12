# Research: sources/cmake/Tests/RunCMake/InterfaceLibrary/IMPORTED_LIBNAME-non-imported-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `^CMake Error at IMPORTED_LIBNAME-non-imported\.cmake:[0-9]+ \(set_property\):; IMPORTED_LIBNAME property may be set only on imported INTERFACE library; targets\.; Call Stack \(most recent call first\):`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `IMPORTED_LIBNAME-non-imported` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `^CMake Error at IMPORTED_LIBNAME-non-imported\.cmake:[0-9]+ \(set_property\):; IMPORTED_LIBNAME property may be set only on imported INTERFACE library; targets\.`. File snapshot: ^CMake Error at IMPORTED_LIBNAME-non-imported\.cmake:[0-9]+ \(set_property\): IMPORTED_LIBNAME property may be set only on imported INTERFACE library targets\.
