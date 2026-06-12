# Research: sources/gcc/libgcc/config/libbid/bid64_round_integral.c

## Purpose
This file implements the family of decimal64 round-to-integral operations. It covers exact signaling behavior and the five rounding-direction entry points required by IEEE 754: nearest-even, nearest-away, toward negative, toward positive, and toward zero.

## Important APIs/data structures
The exported APIs are `bid64_round_integral_exact`, `bid64_round_integral_nearest_even`, `bid64_round_integral_negative`, `bid64_round_integral_positive`, `bid64_round_integral_zero`, and `bid64_round_integral_nearest_away`. All functions use the same core decoded fields: sign, unbiased exponent, coefficient `C1`, decimal digit count `q`, reciprocal-multiply temporaries `P128` and `fstar`, and tables from `bid_internal.h` such as `nr_digits`, `midpoint64`, `ten2mk64`, `shiftright128`, `maskhigh128`, and `onehalf128`.

## Control flow
Each routine follows the same skeleton. It canonicalizes NaNs, preserves infinities, decodes steering-bit and non-steering-bit finite encodings, and returns signed zero with preferred exponent when the coefficient is zero or non-canonical. For finite nonzero values it estimates decimal digits from the coefficient bit length, then branches on the unbiased exponent. If `exp >= 0`, the operand is already integral and is returned unchanged. If `exp` is very negative, the answer collapses to 0, `-1`, or `+1` depending on the rounding direction. Otherwise the function removes `-exp` decimal digits using reciprocal multiplication by `10^-k`, extracts the integer candidate, and inspects the remainder bits to detect midpoint or inexact cases. `bid64_round_integral_exact` adds status-flag updates for invalid signaling NaNs and for inexact rounding, while the directional variants mostly differ only in how they treat discarded fractional digits and midpoints.

## Dependencies
The file depends entirely on `bid_internal.h` for BID masks, reciprocal tables, digit-threshold tables, and exception flag macros. It uses no external library calls and shares its reciprocal-scaling machinery with the integer-conversion files.

## Integration points
These routines are the decimal64 rounding primitives used by language builtins, conversion logic, and other arithmetic operations that need a standardized integral result before packing or range checking. The exact variant also participates in exception semantics, so it must stay synchronized with the library’s global status-flag conventions.

## Risks
The implementation repeats nearly the same decode-and-round pipeline six times, so maintenance drift is the biggest risk. Midpoint handling is especially delicate because nearest-even and nearest-away differ only in a few remainder checks, while directed modes encode sign-sensitive behavior for tiny magnitudes. The exact variant also has more complicated status-setting logic than the non-exact helpers, creating a separate axis for inconsistency.

## Test/build signals
The file has no local tests. Strong regression signals would include signed zero preservation, tiny values around `10^-16` and `10^-17`, midpoint cases for odd and even integer candidates, negative-value behavior for floor/ceil equivalents, and verification that the exact variant raises `INEXACT_EXCEPTION` whenever the non-exact variants would discard fractional digits.
