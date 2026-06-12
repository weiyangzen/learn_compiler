# Research: sources/gcc/libgcc/config/microblaze/mulsi3.S

## Purpose
This file provides signed 32-bit multiplication for MicroBlaze using a shift-and-add loop with explicit operand sign normalization.

## Important APIs/Data Structures
- The exported symbol is `__mulsi3`.
- Inputs arrive in `r5` and `r6`, result leaves in `r3`, and `r4` captures the sign of the final product through an XOR of the original operands.

## Control Flow
- The routine clears `r3`, exits early for zero operands, and computes the sign from the raw operands before negating any negative inputs.
- Its main loop repeatedly shifts the multiplier right, uses carry-out state to decide when to add the current multiplicand into the accumulator, and doubles the multiplicand each round.
- At the end it conditionally negates the accumulated product if the original sign XOR indicated a negative result.

## Dependencies
- The file depends on MicroBlaze shift/carry semantics, delayed returns, and the target ABI for libgcc helpers.
- Linux builds also emit `.note.GNU-stack` metadata.

## Integration Points
- This is the standard out-of-line signed multiply helper GCC can call on MicroBlaze when it does not select a hardware multiply sequence directly.
- It pairs with `muldi3_hard.S`, which handles the wider hard-multiply case.

## Risks
- The sign handling assumes negation to magnitude is sufficient; testing around the most negative integer is therefore important.
- Carry-driven accumulation is compact but less obvious than a textbook `if (b & 1)` loop, increasing maintenance cost for anyone unfamiliar with MicroBlaze condition-code behavior.

## Test/Build Signals
- Validation comes from ordinary integer multiplication regressions plus edge cases like zero, negative operands, and overflow wraparound.
- Successful assembly/linking is a basic build signal because the file uses target-specific delayed return syntax.
