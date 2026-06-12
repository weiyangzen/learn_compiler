# Research: sources/cmake/Tests/RunCMake/find_library/FromPrefixPath-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `FromPrefixPath` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `-- CREATED_LIBRARY='CREATED_LIBRARY-NOTFOUND'; -- CREATED_LIBRARY='[^']*/Tests/RunCMake/find_library/FromPrefixPath-build/lib/libcreated\.a'; -- CREATED_LIBRARY='[^']*/Tests/RunCMake/find_library/FromPrefixPath-build/lib/libcreated\.a'; -- CREATED_LIBRARY='CREATED_LIBRARY-NOTFOUND'`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `FromPrefixPath` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `-- CREATED_LIBRARY='CREATED_LIBRARY-NOTFOUND'; -- CREATED_LIBRARY='[^']*/Tests/RunCMake/find_library/FromPrefixPath-build/lib/libcreated\.a'; -- CREATED_LIBRARY='[^']*/Tests/RunCMake/find_library/FromPrefixPath-build/lib/libcreated\.a'`. File snapshot: -- CREATED_LIBRARY='CREATED_LIBRARY-NOTFOUND' -- CREATED_LIBRARY='[^']*/Tests/RunCMake/find_library/FromPrefixPath-build/lib/libcreated\.a' -- CREATED_LIBRARY='[^']*/Tests/RunCMake/find_library/FromPrefixPath-build/lib/libcreated\.a' -- CREATED_LIBRARY='CREATED_LIBRARY-NOTFOUND'
