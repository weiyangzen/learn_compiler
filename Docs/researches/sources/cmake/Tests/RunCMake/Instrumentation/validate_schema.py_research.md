# Research: sources/cmake/Tests/RunCMake/Instrumentation/validate_schema.py

## Purpose
This text artifact preserves expected observable behavior for the paired test and serves as a comparison target during automated validation.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `import json; import jsonschema; import sys; with open(sys.argv[1], "r", encoding="utf-8-sig") as f:`.

## Control Flow
The file is data-only, so control flow is externalized into the harness that consumes it.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `validate_schema.py` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Signals come from the surrounding RunCMake harness and companion expectation files. File snapshot: import json import jsonschema import sys
