# Research: sources/cmake/Tests/RunCMake/LinkLibrariesStrategy/Basic-REORDER_FREELY-run-stdout.txt

## Purpose
This golden stdout file records the normal console output expected from the paired RunCMake scenario. It acts as a stable assertion surface for build, install, or execution behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `^Library 'B' was linked first\.$`.

## Control Flow
There is no executable control flow in the file itself. The file models the ordered console events that a successful command path should emit.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `Basic-REORDER_FREELY-run` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `^Library 'B' was linked first\.$`. File snapshot: ^Library 'B' was linked first\.$
