# Research: sources/cmake/Tests/RunCMake/MultiLint/CMakeLists copy.txt

## Purpose
This text artifact preserves expected observable behavior for the paired test and serves as a comparison target during automated validation.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `cmake_minimum_required(VERSION 3.10); project(${RunCMake_TEST} NONE); include(${RunCMake_TEST}.cmake)`.

## Control Flow
The file is data-only, so control flow is externalized into the harness that consumes it.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `CMakeLists copy.txt` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Signals come from the surrounding RunCMake harness and companion expectation files. File snapshot: cmake_minimum_required(VERSION 3.10) project(${RunCMake_TEST} NONE) include(${RunCMake_TEST}.cmake)
