# Research: sources/gcc/libgcc/config/or1k/lib1funcs.S

## Purpose
This file implements core OpenRISC libgcc arithmetic helpers in assembly: 32-bit multiply, signed and unsigned divide, and modulo.

## Important APIs/Data Structures
The exported routines are `__mulsi3`, `__udivsi3`, `__umodsi3`, `__divsi3`, and `__modsi3`, plus the hidden shared helper `__udivmodsi3_internal`. The code also contains optional conditional-move paths gated by `__or1k_cmov__`.

## Control Flow
`__mulsi3` uses the standard shift-and-add multiplication loop over the multiplier bits. `__udivmodsi3_internal` performs restoring division by left-shifting the divisor and mask until aligned, then shifting back while updating quotient and remainder. `__umodsi3` reuses the helper and returns the remainder register. The signed variants normalize operand signs, tail-call or call into the unsigned helper, then negate the quotient or remainder as required by C semantics.

## Dependencies
The implementation depends on OpenRISC register conventions, optional `l.cmov`, and CFI directives so unwinding metadata stays correct for the non-leaf wrappers.

## Integration Points
These are canonical libgcc runtime entry points that GCC emits for arithmetic builtins on OR1K when hardware instructions are unavailable or not directly selected.

## Risks
Division-by-zero handling is minimal and returns zero through the helper path rather than trapping. The signed wrappers rely on the helper preserving `r13`, so edits to the shared helper could break all wrapper returns. The tail-call optimization path also couples semantics tightly to the shared internal symbol.

## Test/Build Signals
Signals include successful assembly with and without `__or1k_cmov__`, correct CFI generation, and runtime coverage for positive/negative division, remainder sign rules, `INT_MIN`, and zero-divisor behavior.
