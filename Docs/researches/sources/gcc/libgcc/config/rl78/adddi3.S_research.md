# Research: sources/gcc/libgcc/config/rl78/adddi3.S

## Purpose
This file implements 64-bit integer addition for the RL78 target.

## Important APIs/Data Structures
- Exported function `___adddi3`.
- Uses RL78 virtual-register naming from `vregs.h`.
- Returns the 64-bit result across `r8` through `r15`.

## Control Flow
- Uses `hl = sp` for indexed stack access.
- Adds the low 16-bit chunk with `addw`, then propagates carry through the middle bytes using byte-wise `addc`.
- Handles the top 16-bit chunk by conditionally incrementing for the prior carry before `addw`.

## Dependencies
- Depends on `vregs.h` register aliases and RL78 calling convention/stack layout.

## Integration Points
- Used by GCC when RL78 needs a libgcc helper for DImode addition.

## Risks
- Carry propagation is split across 8-bit and 16-bit operations because RL78 lacks `addwc`; edits can easily break cross-byte carry handling.

## Test/Build Signals
- Validate multiword addition with carries crossing every byte boundary.
