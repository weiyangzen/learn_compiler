# Research: sources/cmake/Tests/RunCMake/file/GLOB-CONFIGURE_DEPENDS-RerunCMake-rebuild_second-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `GLOB-CONFIGURE_DEPENDS-RerunCMake-rebuild_second` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `.*Running CMake on GLOB-CONFIGURE_DEPENDS-RerunCMake; .*0c3ceab9daa7914fde7410c34cae4049e140aa51`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `GLOB-CONFIGURE_DEPENDS-RerunCMake-rebuild_second` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `.*Running CMake on GLOB-CONFIGURE_DEPENDS-RerunCMake; .*0c3ceab9daa7914fde7410c34cae4049e140aa51`. File snapshot: .*Running CMake on GLOB-CONFIGURE_DEPENDS-RerunCMake .*0c3ceab9daa7914fde7410c34cae4049e140aa51
