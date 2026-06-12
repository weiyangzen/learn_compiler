# Research: sources/gcc/libgcc/config/libbid/bid64_to_int32.c

## Purpose
This file implements the full decimal64-to-signed-32-bit conversion family. It provides multiple entry points for nearest-even, nearest-away, truncation, floor, ceil, and their exact/inexact-reporting variants, while enforcing range checks and IEEE exception semantics.

## Important APIs/data structures
The exported APIs are `bid64_to_int32_rnint`, `bid64_to_int32_xrnint`, `bid64_to_int32_floor`, `bid64_to_int32_xfloor`, `bid64_to_int32_ceil`, `bid64_to_int32_xceil`, `bid64_to_int32_int`, `bid64_to_int32_xint`, `bid64_to_int32_rninta`, and `bid64_to_int32_xrninta`. Shared state across the routines includes decoded sign/exponent/coefficient fields, digit-count estimates from `nr_digits`, decimal tables such as `ten2k64`, `midpoint64`, `ten2mk64`, `ten2mk128trunc`, `shiftright128`, `maskhigh128`, and `onehalf128`, plus `UINT128` temporaries `P128` and `fstar` for reciprocal-based digit removal.

## Control flow
All ten routines follow the same high-level pipeline. They reject NaN and infinity with `INVALID_EXCEPTION` and the integer-indefinite result `0x80000000`, decode the finite operand, and treat zero or non-canonical values as zero. They then estimate the decimal digit count from the coefficient’s bit length, compute the unbiased exponent, and perform an early range screen using `q + exp`. Large values are rejected before rounding by comparing scaled coefficients against signed 32-bit thresholds such as `2^31`, `2^31 +/- 1`, or `2^31 +/- 1/2`, depending on the rounding rule. Once a value is proven in range, the routine either returns 0/±1 for tiny magnitudes, multiplies by a decimal power of ten when `exp > 0`, or removes `-exp` trailing digits through reciprocal multiplication when `exp < 0`. The remainder bits then drive midpoint correction, directed-rounding adjustments, and optional `INEXACT_EXCEPTION` setting for the `x*` variants. The differences among the ten entry points are mostly concentrated in their boundary constants, midpoint policy, and whether they report inexact.

## Dependencies
The file depends on `bid_internal.h` for masks, tables, wide multiply helpers, and exception flag macros. It does not call higher-level conversion layers; instead it encodes the decimal-to-integer algorithm directly and serves as the semantic base for smaller-width adapters such as `bid64_to_int16.c`.

## Integration points
This file is the central signed-integer conversion backend for decimal64. The int16 conversion layer delegates to it, and compiler-generated runtime helpers for casts or builtins will likely route through these functions. Its rounding behavior must also agree with `bid64_round_integral.c`, since both remove decimal digits with similar reciprocal-multiply logic.

## Risks
The strongest risk is maintenance drift across ten near-duplicate functions. Each routine has slightly different overflow thresholds and midpoint decisions, so a fix applied to one mode can easily be missed in the others. The pre-rounding overflow comparisons are also subtle because they depend on scaled decimal constants representing `2^31`, `2^31-1`, or half-step offsets; mistakes there would only appear near extreme boundaries.

## Test/build signals
There are no local tests. High-value regression signals include positive and negative values around `INT32_MIN`, `INT32_MAX`, and half-integer boundaries; tiny sub-unit values for each rounding direction; non-canonical finite encodings treated as zero; and consistency between the `x*` variants and their non-`x` counterparts except for `INEXACT_EXCEPTION` reporting.
