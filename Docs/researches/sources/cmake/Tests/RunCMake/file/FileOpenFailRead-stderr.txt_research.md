# Research: sources/cmake/Tests/RunCMake/file/FileOpenFailRead-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `FileOpenFailRead` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `CMake Error at FileOpenFailRead\.cmake:[0-9]+ \(file\):; file failed to open for reading \(.*\):; .*/Tests/RunCMake/file/does_not_exist/file\.txt; Call Stack \(most recent call first\):`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `FileOpenFailRead` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `CMake Error at FileOpenFailRead\.cmake:[0-9]+ \(file\):; file failed to open for reading \(.*\):; .*/Tests/RunCMake/file/does_not_exist/file\.txt`. File snapshot: CMake Error at FileOpenFailRead\.cmake:[0-9]+ \(file\): file failed to open for reading \(.*\): .*/Tests/RunCMake/file/does_not_exist/file\.txt Call Stack \(most recent call first\):
