# Research: sources/gcc/libgcc/config/libbid/bid64_rem.c

## Purpose
This file implements `bid64_rem`, the decimal64 remainder operation. It computes the IEEE-style remainder by aligning exponents, performing coefficient division, and applying the “nearest integer quotient with ties to even” adjustment that determines the signed remainder.

## Important APIs/data structures
The only exported routine is `bid64_rem`. Core state includes decoded signs, exponents, and coefficients for both operands, `Q` and `R` quotient/remainder intermediates, a `UINT128 CY` temporary for scaled divisors, and digit-estimation helpers based on `estimate_decimal_digits` and `power10_table_128`.

## Control flow
The function unpacks both operands first and handles all specials up front: NaNs propagate, infinities produce invalid when used as the dividend against finite `y`, zero divisors produce invalid, and infinite divisors return the finite dividend unchanged. For finite operands, it compares exponents. If `x` already has the smaller or equal exponent, it scales `y` up once, performs a 64-bit divide, and then adjusts the remainder by comparing `2*R` against the scaled divisor, flipping sign on ties-to-even cases when needed. If `x` has the larger exponent, it loops: estimate digits in the current coefficient, scale the dividend up toward an 18-digit chunk, divide by the unscaled divisor coefficient, keep only the remainder, and repeat until exponents are aligned. The final remainder then goes through the same `2*R` comparison to select the signed minimal remainder.

## Dependencies
The file depends on `bid_internal.h` for decoding, power-of-ten tables, packing helpers, and wide multiplication. It uses only integer arithmetic and does not call the library’s higher-level division engine.

## Integration points
This routine is the decimal64 remainder primitive used by any language or runtime path that exposes IEEE remainder semantics. Its quotient tie-breaking logic must match the behavior assumed by integer conversion and rounding code when they reason about nearest-even decisions.

## Risks
The repeated scale-divide-remainder loop is sensitive to off-by-one errors in digit estimation and exponent decrementing. The sign flip logic after the `2*R` comparison is also subtle, because it encodes the nearest-even quotient rule indirectly through the remainder magnitude. Special-case behavior around zero, infinity, and NaN propagation is another area where divergence from the decimal128 implementation would be easy to miss.

## Test/build signals
There are no local tests or assertions. Useful regression signals include exact zero remainders, tie cases where `2*R == divisor`, large exponent differences that trigger the looped reduction path, cases where `|x| < |y|` should return `x`, and invalid exceptions for infinite dividends or zero divisors.
