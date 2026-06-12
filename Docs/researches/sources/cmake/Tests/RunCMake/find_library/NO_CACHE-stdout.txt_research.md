# Research: sources/cmake/Tests/RunCMake/find_library/NO_CACHE-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `NO_CACHE` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `-- LIB_exists='.+/Tests/RunCMake/find_library/lib/libPrefixInPATH\.a'; -- LIB_doNotExists='LIB_doNotExists-NOTFOUND'; --[ ]+; -- Policy CMP0125 = OLD`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `NO_CACHE` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `-- LIB_exists='.+/Tests/RunCMake/find_library/lib/libPrefixInPATH\.a'; -- LIB_doNotExists='LIB_doNotExists-NOTFOUND'; --[ ]+`. File snapshot: -- LIB_exists='.+/Tests/RunCMake/find_library/lib/libPrefixInPATH\.a' -- LIB_doNotExists='LIB_doNotExists-NOTFOUND' --[ ]+ -- Policy CMP0125 = OLD
