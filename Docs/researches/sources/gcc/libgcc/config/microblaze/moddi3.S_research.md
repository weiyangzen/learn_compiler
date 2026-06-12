# Research: sources/gcc/libgcc/config/microblaze/moddi3.S

## Purpose
This file implements signed 64-bit remainder for MicroBlaze with a two-word long-division algorithm over high and low halves of both operands.

## Important APIs/Data Structures
- The exported symbol is `__moddi3`.
- Input operands arrive as high/low word pairs in `r5:r6` and `r7:r8`, while the routine uses registers such as `r27` for sign and `r29:r30` for quotient staging.
- Saved registers `r25` through `r30` preserve loop state and partial arithmetic across the routine.

## Control Flow
- The routine saves state, detects zero dividend and zero divisor cases, and determines the sign of the final remainder from the dividend side.
- It normalizes negative operands into positive magnitudes across both words, initializes a 64-iteration count, and then shifts the dividend pair left until the leading `1` is positioned.
- The main loop shifts the partial remainder pair, compares it against the divisor pair, performs a conditional two-word subtraction, and shifts the quotient staging registers.
- At completion it conditionally negates the remainder pair, restores saved registers, and returns through the common epilogue.

## Dependencies
- The file depends on MicroBlaze multiword arithmetic idioms such as `ADDC`, `RSUBC`, and delayed branches, plus the target ABI for 64-bit helper argument packing.
- Linux builds emit `.note.GNU-stack` metadata exactly like the other MicroBlaze assembly helpers.

## Integration Points
- This helper is the out-of-line libgcc implementation for 64-bit signed `%` on MicroBlaze.
- It extends the 32-bit division pattern used in the smaller helpers to a two-word dividend/divisor representation.

## Risks
- The multiword sign-normalization and subtract/borrow choreography is dense and register-heavy, so small changes are likely to create silent corner-case breakage.
- As with `divsi3.S`, the file uses explicit zero-case branches instead of a hardware fault model, so semantic expectations must be tested, not assumed.

## Test/Build Signals
- Validation needs 64-bit remainder tests across sign combinations, large high-word values, and divisor edge cases.
- Successful assembly is also a useful signal because the routine uses a wide range of carry/borrow-sensitive instructions.
