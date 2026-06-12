# Research: sources/gcc/libgcc/config/rl78/fpbit-sf.S

## Purpose
Implements RL78 single-precision support routines for sign changes, comparisons, NaN/zero detection, and float/int conversions that libgcc emits when hardware floating point is unavailable.

## Important APIs/data structures
- Exported entry points include `___negsf2`, `___cmpsf2`, `___eqsf2`, `___nesf2`, `___lesf2`, `___ltsf2`, `___gesf2`, `___gtsf2`, `___unordsf2`, `___fixsfsi`, `___fixunssfsi`, `___floatsisf`, and `___floatunsisf`.
- Internal helpers `__int_isnan`, `__int_eithernan`, `__int_iszero`, `__int_cmpsf`, `__int_fixunssfsi`, and `__int_floatunsisf` centralize IEEE-754 special-case logic.
- The file operates on raw 32-bit `SFmode` layout described in comments and uses RL78 virtual-register aliases from `vregs.h`.

## Control flow
- Comparison entry points first classify NaNs through `__int_eithernan`, then route through `__int_cmpsf` for sign-aware magnitude comparison with explicit zero handling.
- Conversion-to-integer code special-cases infinities and NaNs, then shifts mantissa bits according to the biased exponent to produce signed or unsigned 32-bit integers.
- Conversion-from-integer code builds exponent and mantissa fields manually, normalizes the result, and packs the final sign/exponent/fraction bytes into `r8`-`r11`.

## Dependencies
- Includes `vregs.h` for register aliases and section/function macros.
- Shares NaN/zero semantics with `fpmath-sf.S`, which calls these helpers.

## Integration points
- Provides the RL78 libgcc ABI entry points that GCC lowers for scalar float comparisons and integer conversions.
- Internal helpers are reused by `fpmath-sf.S` for `add`, `sub`, `mul`, and `div`.

## Risks
- The code depends on exact RL78 stack layouts and byte ordering; ABI drift would silently break results.
- NaN and infinity handling is intentionally policy-driven rather than trap-driven, so mismatches with other soft-fp implementations are possible.
- Signed conversion overflow paths rely on hand-coded saturation and two's-complement negation.

## Test/build signals
- Built as RL78 assembly and linked into libgcc soft-float support.
- Good coverage signals are compiler-rt style tests for `cmp`, `unord`, `fix`, and `float` builtins around `0`, `-0`, denormals, infinities, and NaNs.

