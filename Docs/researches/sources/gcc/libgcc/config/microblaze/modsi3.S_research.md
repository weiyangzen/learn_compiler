# Research: sources/gcc/libgcc/config/microblaze/modsi3.S

## Purpose
This file implements signed 32-bit remainder for MicroBlaze with a software long-division remainder loop and explicit dividend-sign restoration.

## Important APIs/Data Structures
- The exported symbol is `__modsi3`.
- The documented ABI takes operands in `r5` and `r6` and returns the remainder in `r3`.
- Registers `r28` through `r31` are saved and reused for sign, loop count, quotient staging, and trial subtraction.

## Control Flow
- The routine checks divisor-zero and dividend-zero cases up front, recording the dividend sign in `r28` when needed.
- It converts negative inputs to magnitudes, initializes the remainder accumulator in `r3`, a quotient staging register in `r30`, and a 32-bit loop counter in `r29`.
- A leading-bit search and subsequent shift/subtract loop mirror the division helper, but the final returned value is the remainder accumulator rather than the quotient staging register.
- Before returning, it negates the remainder if the original dividend was negative, then restores registers and exits.

## Dependencies
- The file depends on MicroBlaze calling conventions and the same shift/carry instruction set used by `divsi3.S`.
- On Linux it adds `.note.GNU-stack` metadata.

## Integration Points
- GCC lowers signed `%` to this helper on MicroBlaze when it needs an out-of-line runtime call.
- The algorithm is closely related to the division helper, ensuring quotient and remainder helpers follow the same magnitude-processing rules.

## Risks
- The special branch for `0x80000000`-like negative values shows that leading-bit handling is edge-case sensitive.
- The divide-by-zero path returns zero through a shared exit block, so callers and tests must treat that policy as target-specific behavior rather than generic C semantics.

## Test/Build Signals
- The strongest signal is passing MicroBlaze modulus regressions across positive/negative cases and extreme values.
- Build confidence also comes from the fact that this helper shares much of its machinery with `divsi3.S`; if one changes, the other should usually be retested.
