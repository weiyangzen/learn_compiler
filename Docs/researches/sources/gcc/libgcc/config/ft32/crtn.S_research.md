# Research: sources/gcc/libgcc/config/ft32/crtn.S

## Purpose
This file closes the FT32 `.init` and `.fini` sections by emitting their final `return` instructions.

## Important APIs/Data Structures
- Contains only the `.init` and `.fini` trailers.

## Control Flow
- Straight returns from each section.

## Dependencies
- Must match the section-opening contract from `ft32/crti.S`.

## Integration Points
- Final trailer for FT32 constructor/destructor sections.

## Risks
- Minimal but ABI-sensitive.

## Test/Build Signals
- Successful constructor/destructor execution is the relevant signal.
