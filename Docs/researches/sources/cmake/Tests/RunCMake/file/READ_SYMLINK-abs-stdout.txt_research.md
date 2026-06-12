# Research: sources/cmake/Tests/RunCMake/file/READ_SYMLINK-abs-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `READ_SYMLINK-abs` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `^-- result: '0'; -- target: '[^']*/Tests/RunCMake/file/READ_SYMLINK-target.txt'$`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
The artifact depends on the paired scenario and any named companions such as `/Tests/RunCMake/file/READ_SYMLINK-target.txt`. Its primary external dependency is the RunCMake comparison harness.

## Integration Points
It integrates as a golden artifact for the `READ_SYMLINK-abs` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `^-- result: '0'; -- target: '[^']*/Tests/RunCMake/file/READ_SYMLINK-target.txt'$`. File snapshot: ^-- result: '0' -- target: '[^']*/Tests/RunCMake/file/READ_SYMLINK-target.txt'$
