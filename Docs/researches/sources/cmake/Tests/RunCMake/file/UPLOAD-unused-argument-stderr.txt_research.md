# Research: sources/cmake/Tests/RunCMake/file/UPLOAD-unused-argument-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `UPLOAD-unused-argument` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `^CMake Warning \(author\) at UPLOAD-unused-argument\.cmake:[0-9]+ \(file\):; Unexpected argument: JUNK; Call Stack \(most recent call first\):; CMakeLists\.txt:[0-9]+ \(include\)`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `UPLOAD-unused-argument` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `^CMake Warning \(author\) at UPLOAD-unused-argument\.cmake:[0-9]+ \(file\):; Unexpected argument: JUNK; Call Stack \(most recent call first\):`. File snapshot: ^CMake Warning \(author\) at UPLOAD-unused-argument\.cmake:[0-9]+ \(file\): Unexpected argument: JUNK Call Stack \(most recent call first\): CMakeLists\.txt:[0-9]+ \(include\)
