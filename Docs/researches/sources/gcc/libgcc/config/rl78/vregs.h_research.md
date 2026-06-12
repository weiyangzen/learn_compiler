# Research: sources/gcc/libgcc/config/rl78/vregs.h

## Purpose
Defines RL78 virtual-register aliases and convenience macros used by the target's assembly sources.

## Important APIs/data structures
- Maps `r_0`-`r_7` and `r8`-`r23` to fixed addresses, with different assignments for `__RL78_G10__` versus other RL78 variants.
- Defines `START_ANOTHER_FUNC`, `START_FUNC`, `END_ANOTHER_FUNC`, and `END_FUNC` macros to create per-function text sections and ELF metadata.

## Control flow
- No runtime logic; the header purely shapes assembly naming, register selection, and section layout.

## Dependencies
- Consumed by nearly every RL78 assembly helper in this subset.

## Integration points
- Centralizes function-section garbage-collection friendliness and target-specific virtual register naming across the RL78 libgcc implementation.

## Risks
- Any alias change would affect every including assembly file.
- The G10/non-G10 split is a key compatibility boundary for the whole RL78 assembly runtime.

## Test/build signals
- Build signal is broad: if this header is wrong, many RL78 assembly files fail or misbehave.
- Integration testing should compile both G10 and non-G10 libgcc variants.

