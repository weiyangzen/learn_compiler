# Research: sources/gcc/libgcc/config/rs6000/floatuntikf-sw.c

## Purpose
Implements software conversion from unsigned 128-bit integer to IEEE quad on PPC64.

## Important APIs/data structures
- Exports `__floatuntikf_sw`.
- Uses the same soft-fp conversion macros as the signed variant, but with unsigned input.

## Control flow
- Initializes rounding mode state, converts the unsigned integer into a quad soft-fp object, packs it, handles exceptions, and returns.

## Dependencies
- Requires `_ARCH_PPC64`.
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Software side of unsigned 128-bit to IEEE quad conversion, optionally chosen via ifunc.

## Risks
- Very large integers stress mantissa rounding and exponent generation, so regression risk lives mostly in the shared soft-fp macros.

## Test/build signals
- Tests should cover `0`, `1`, top-bit-only values, `2^127`, and full-range unsigned extremes.

