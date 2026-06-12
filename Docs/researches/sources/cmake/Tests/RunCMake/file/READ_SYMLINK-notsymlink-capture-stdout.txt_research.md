# Research: sources/cmake/Tests/RunCMake/file/READ_SYMLINK-notsymlink-capture-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `READ_SYMLINK-notsymlink-capture` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `-- result: 'READ_SYMLINK requested of path that is not a symlink:; [^']*/Tests/RunCMake/file/READ_SYMLINK-notsymlink-capture-build/rel\.sym'`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `READ_SYMLINK-notsymlink-capture` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `-- result: 'READ_SYMLINK requested of path that is not a symlink:; [^']*/Tests/RunCMake/file/READ_SYMLINK-notsymlink-capture-build/rel\.sym'`. File snapshot: -- result: 'READ_SYMLINK requested of path that is not a symlink: [^']*/Tests/RunCMake/file/READ_SYMLINK-notsymlink-capture-build/rel\.sym'
