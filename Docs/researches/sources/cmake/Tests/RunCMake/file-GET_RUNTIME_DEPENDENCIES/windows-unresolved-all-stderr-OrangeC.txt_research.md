# Research: sources/cmake/Tests/RunCMake/file-GET_RUNTIME_DEPENDENCIES/windows-unresolved-all-stderr-OrangeC.txt

## Purpose
This text fixture supports the `windows-unresolved-all-stderr-OrangeC` scenario in the `file-GET_RUNTIME_DEPENDENCIES` test area by preserving an expected input or output artifact for the RunCMake harness.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `^CMake Error at cmake_install\.cmake:[0-9]+ \(file\):; file Could not resolve runtime dependencies:; UNRESOLVED\.DLL$`.

## Control Flow
This is data-only content, so control flow lives in the harness that reads or compares it.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `windows-unresolved-all-stderr-OrangeC` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Signals come from the surrounding RunCMake harness and companion expectation files. File snapshot: ^CMake Error at cmake_install\.cmake:[0-9]+ \(file\): file Could not resolve runtime dependencies: UNRESOLVED\.DLL$
