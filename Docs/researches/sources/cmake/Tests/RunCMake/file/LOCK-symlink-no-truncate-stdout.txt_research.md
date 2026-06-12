# Research: sources/cmake/Tests/RunCMake/file/LOCK-symlink-no-truncate-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `LOCK-symlink-no-truncate` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `-- Original content: IMPORTANT DATA THAT MUST NOT BE DESTROYED; -- Lock result: 0; -- Final content: IMPORTANT DATA THAT MUST NOT BE DESTROYED; -- PASS: Symlink target was not truncated`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `LOCK-symlink-no-truncate` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `-- Original content: IMPORTANT DATA THAT MUST NOT BE DESTROYED; -- Lock result: 0; -- Final content: IMPORTANT DATA THAT MUST NOT BE DESTROYED`. File snapshot: -- Original content: IMPORTANT DATA THAT MUST NOT BE DESTROYED -- Lock result: 0 -- Final content: IMPORTANT DATA THAT MUST NOT BE DESTROYED -- PASS: Symlink target was not truncated
