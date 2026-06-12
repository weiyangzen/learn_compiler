# Research: sources/gcc/libgcc/config/rl78/rl78-divmod.h

## Purpose
Defines a macro-parameterized division and modulus template used to instantiate RL78 libgcc helpers for multiple integer modes.

## Important APIs/data structures
- Declares and defines `udivmod*4`, `__div*3`, `__mod*3`, `__udiv*3`, and `__umod*3` through the `C3`/`NAME_MODE` macro scheme.
- Uses `UINT_TYPE`, `SINT_TYPE`, `word_type`, and `BITS_MINUS_1` supplied by the including translation unit.

## Control flow
- The unsigned core left-shifts the denominator and bit mask until aligned with the numerator, then performs restoring division while building quotient bits.
- Signed division and modulus wrappers normalize signs, call the unsigned core, and reapply the expected sign to the result or remainder.

## Dependencies
- Requires the including file to define type and naming macros correctly.

## Integration points
- Included by RL78 configuration sources to manufacture width-specific `div`/`mod` builtins without duplicating logic.

## Risks
- Division-by-zero behavior is not defended locally and follows whatever generic libgcc contract the caller expects.
- Signed wrappers negate operands directly, so minimum-negative edge cases depend on the target type widths and libgcc conventions.

## Test/build signals
- High-value tests compare quotient and remainder pairs for positive and negative operands, especially around powers of two and extremal values.
- Build signal is successful macro instantiation in the including source files.

