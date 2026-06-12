# Research: sources/cmake/Tests/RunCMake/file/READ_ELF-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `READ_ELF` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `^CMake Error at READ_ELF\.cmake:1 \(file\):; file READ_ELF must be called with at least three additional arguments\.; Call Stack \(most recent call first\):; CMakeLists\.txt:[0-9]+ \(include\)`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `READ_ELF` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `^CMake Error at READ_ELF\.cmake:1 \(file\):; file READ_ELF must be called with at least three additional arguments\.; Call Stack \(most recent call first\):`. File snapshot: ^CMake Error at READ_ELF\.cmake:1 \(file\): file READ_ELF must be called with at least three additional arguments\. Call Stack \(most recent call first\): CMakeLists\.txt:[0-9]+ \(include\)
