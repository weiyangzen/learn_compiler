# Research: sources/gcc/libgcc/config/fr30/crtn.S

## Purpose
This file closes the FR30 `.init` and `.fini` sections with the epilogue that unwinds the frame established in `crti.S`.

## Important APIs/Data Structures
- Emits `leave`, reloads `rp`, and returns for both sections.

## Control Flow
- Straight-line epilogues only.

## Dependencies
- Must match the frame setup from `fr30/crti.S`.

## Integration Points
- Final linked trailer for FR30 startup and finalization sections.

## Risks
- Small but ABI-sensitive; stack mismatch would corrupt constructor/destructor returns.

## Test/Build Signals
- Successful startup/teardown execution is the relevant signal.
