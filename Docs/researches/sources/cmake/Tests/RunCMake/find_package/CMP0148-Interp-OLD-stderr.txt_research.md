# Research: sources/cmake/Tests/RunCMake/find_package/CMP0148-Interp-OLD-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `CMP0148-Interp-OLD` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `^CMake Warning \(deprecated\) at CMP0148-Interp-OLD\.cmake:[0-9]+ \(cmake_policy\):; The OLD behavior for policy CMP0148 will be removed from a future version; of CMake\.; The cmake-policies\(7\) manual explains that the OLD behaviors of all`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `CMP0148-Interp-OLD` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `^CMake Warning \(deprecated\) at CMP0148-Interp-OLD\.cmake:[0-9]+ \(cmake_policy\):; The OLD behavior for policy CMP0148 will be removed from a future version; of CMake\.`. File snapshot: ^CMake Warning \(deprecated\) at CMP0148-Interp-OLD\.cmake:[0-9]+ \(cmake_policy\): The OLD behavior for policy CMP0148 will be removed from a future version of CMake\. The cmake-policies\(7\) manual explains that the OLD behaviors of all
