# Research: sources/cmake/Tests/RunCMake/find_package/ComponentRecursion-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `ComponentRecursion` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `-- ComponentTest_FIND_REQUIRED_A '1'; -- ComponentTest_FIND_REQUIRED_B '0'; -- ComponentTest_FIND_REQUIRED_C '0'`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `ComponentRecursion` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `-- ComponentTest_FIND_REQUIRED_A '1'; -- ComponentTest_FIND_REQUIRED_B '0'; -- ComponentTest_FIND_REQUIRED_C '0'`. File snapshot: -- ComponentTest_FIND_REQUIRED_A '1' -- ComponentTest_FIND_REQUIRED_B '0' -- ComponentTest_FIND_REQUIRED_C '0'
