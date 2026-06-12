# Research: sources/gcc/libgcc/config/bfin/lib1funcs.S

## Purpose
This file implements a focused set of Blackfin `libgcc` arithmetic helpers in assembly: signed and unsigned 32-bit division/modulo, high-part multiplication helpers, and 64-bit multiplication. These are the target-specific fallback routines GCC emits when the hardware instruction set or code generator needs out-of-line support.

## Important APIs/Data Structures
- Signed helpers: `___divsi3`, `___modsi3`.
- Unsigned helpers: `___udivsi3`, `___umodsi3`.
- High-part multiplication: `___umulsi3_highpart`, `___smulsi3_highpart`.
- 64-bit multiplication: `___muldi3`.
- Register usage is ABI-specific and explicit; for example signed division normalizes `R0` and `R1`, tracks sign in `R7`, and delegates to `___udivsi3`.

## Control Flow
`___divsi3` saves return state, normalizes dividend and divisor signs, calls `___udivsi3`, then conditionally negates the quotient. `___modsi3` reuses signed division by computing `a - (a / b) * b`. `___udivsi3` performs a looped restoring-style unsigned division over 32 iterations using `ROT`, `LSETUP`, remainder tracking in `R3`, and a complemented quotient fixup at the end; `___umodsi3` simply returns that remainder. The high-part multiply helpers compute only the upper word using accumulator instructions. `___muldi3` uses ten 16-bit partial products and carefully discards sign-dependent high contributions that do not affect the low 64-bit result.

## Dependencies
- Depends on Blackfin instruction-set features such as `LSETUP`, accumulators `A0/A1`, packed halfword multiply modes, and ABI register conventions.
- Build selection is controlled by `L_divsi3`, `L_modsi3`, `L_udivsi3`, `L_umodsi3`, `L_umulsi3_highpart`, `L_smulsi3_highpart`, and `L_muldi3`.

## Integration Points
- These are canonical libgcc helper symbols used by GCC-generated Blackfin code.
- `___modsi3` and `___divsi3` are explicitly layered over `___udivsi3`, so the helpers are internally coupled rather than independent.
- The 64-bit multiply routine is a standalone implementation but still follows the same ABI export pattern.

## Risks
- The routines rely on exact register and accumulator semantics; small instruction-order changes can break carry/sign behavior.
- `___modsi3` inherits any quotient bug from `___divsi3` and then compounds it into the remainder.
- The signed-multiply discussion in `___muldi3` is subtle: it intentionally relies on discarded high halves to justify unsigned partial products, which is easy to break if the result width changes.

## Test/Build Signals
- Each routine is guarded by an `L_*` macro, showing this source is compiled selectively for requested libgcc helpers.
- Exported names use the expected triple-underscore Blackfin libgcc symbol convention.
- The extensive comment block above `___muldi3` is a strong correctness signal for how the partial-product schedule is intended to work.
