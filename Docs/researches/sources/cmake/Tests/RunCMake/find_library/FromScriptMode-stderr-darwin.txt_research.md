# Research: sources/cmake/Tests/RunCMake/find_library/FromScriptMode-stderr-darwin.txt

## Purpose
This text fixture supports the `FromScriptMode-stderr-darwin` scenario in the `find_library` test area by preserving an expected input or output artifact for the RunCMake harness.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `.*find_library considered the following locations.*; .*liblibrary_no_exist\(\\.tbd\|\\.dylib\|\\.so\|\\.a\).*; .*The item was found at.*; .*lib/libcreated\.a.*`.

## Control Flow
This is data-only content, so control flow lives in the harness that reads or compares it.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `FromScriptMode-stderr-darwin` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Signals come from the surrounding RunCMake harness and companion expectation files. File snapshot: .*find_library considered the following locations.* .*liblibrary_no_exist\(\\.tbd\|\\.dylib\|\\.so\|\\.a\).* .*The item was found at.* .*lib/libcreated\.a.*
