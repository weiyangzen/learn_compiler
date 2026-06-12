# Research: sources/cmake/Tests/RunCMake/file-STRINGS/CMP0159-WARN-stderr.txt

## Purpose
This golden stderr file captures the expected diagnostic stream for the `CMP0159-WARN` scenario. It locks down failure or warning wording that the harness compares against actual output.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `CMake Warning \(policy\) at CMP0159-Common\.cmake:[0-9]+ \(file\):; Policy CMP0159 is not set: file\(STRINGS\) with REGEX updates; CMAKE_MATCH_<n>\.  Run "cmake --help-policy CMP0159" for policy details\.; Use the cmake_policy command to set the policy and suppress this warning\.`.

## Control Flow
The file itself does not execute logic. Its effective flow is upstream: a failing or warning path emits diagnostics, and the harness compares actual stderr to this stored expectation.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `CMP0159-WARN` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `CMake Warning \(policy\) at CMP0159-Common\.cmake:[0-9]+ \(file\):; Policy CMP0159 is not set: file\(STRINGS\) with REGEX updates; CMAKE_MATCH_<n>\.  Run "cmake --help-policy CMP0159" for policy details\.`. File snapshot: CMake Warning \(policy\) at CMP0159-Common\.cmake:[0-9]+ \(file\): Policy CMP0159 is not set: file\(STRINGS\) with REGEX updates CMAKE_MATCH_<n>\.  Run "cmake --help-policy CMP0159" for policy details\. Use the cmake_policy command to set the policy and suppress this warning\.
