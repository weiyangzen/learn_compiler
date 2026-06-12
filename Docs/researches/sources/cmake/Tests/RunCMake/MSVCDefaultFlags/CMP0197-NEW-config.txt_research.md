# Research: sources/cmake/Tests/RunCMake/MSVCDefaultFlags/CMP0197-NEW-config.txt

## Purpose
This text artifact preserves expected observable behavior for the paired test and serves as a comparison target during automated validation.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `[ ,][/-][Mm][Aa][Cc][Hh][Ii][Nn][Ee]:[A-Za-z0-9_]+[ ]|[Vv][Cc](98|7)\\\\[Bb][Ii][Nn]\\\\[Ll][Ii][Nn][Kk]\.[Ee][Xx][Ee]"? [^; ]*@[^ ]+\\\\nm`.

## Control Flow
The file is data-only, so control flow is externalized into the harness that consumes it.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `CMP0197-NEW-config.txt` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Signals come from the surrounding RunCMake harness and companion expectation files. File snapshot: [ ,][/-][Mm][Aa][Cc][Hh][Ii][Nn][Ee]:[A-Za-z0-9_]+[ ]|[Vv][Cc](98|7)\\\\[Bb][Ii][Nn]\\\\[Ll][Ii][Nn][Kk]\.[Ee][Xx][Ee]"? [^ ]*@[^ ]+\\\\nm
