# Research: sources/gcc/libgcc/floatunsisf.c

## Purpose
`floatunsisf.c` implements `__floatunsisf`, converting an unsigned single-word integer to single precision with attention to correct rounding when the high bit is set.

## Important APIs/data structures
- Typedefs: `SItype`, `USItype`, and `SFtype`.
- Exported function: `SFtype __floatunsisf(USItype u)`.

## Control flow
- The function casts `u` to signed `SItype`.
- If the cast is non-negative, it simply returns `(SFtype)s`.
- If the cast is negative, it computes `(u & 1) | (u >> 1)`, converts that signed value to float, then multiplies by `2.0`. This preserves a sticky bit so rounding remains correct when a nonzero low bit is shifted out.

## Dependencies
- No headers or helper calls; only GCC mode typedefs and `__CHAR_BIT__`-sized arithmetic assumptions.

## Integration points
- Used by GCC’s runtime lowering for unsigned-int to float conversions on targets that need a helper routine.
- Closely mirrors the compiler’s `expand_float` logic noted in the comment.

## Risks
- The special rounding path is compact but subtle; changing it carelessly would bias conversions for high unsigned values.
- Like sibling helpers, it assumes the signed cast path is well-defined for libgcc’s intended targets.

## Test/build signals
- Main validation is exact rounding near the upper half of the unsigned range, not just nominal conversion.
- The function should compile to a single exported symbol with no external dependencies.
- Regression tests should include odd high-bit-set values to exercise the sticky-bit logic.
