# Research: sources/gcc/libgcc/config/libbid/bid128_round_integral.c

## Purpose
This file implements decimal128 rounding-to-integer operations across several IEEE rounding modes. It provides both the exact variant that raises inexact when digits are discarded and fixed-mode helpers for nearest-even, nearest-away, toward zero, toward positive infinity, and toward negative infinity.

## Important APIs/data structures
The exported functions are `bid128_round_integral_exact`, `bid128_round_integral_nearest_even`, `bid128_round_integral_negative`, `bid128_round_integral_positive`, `bid128_round_integral_zero`, and `bid128_round_integral_nearest_away`. Shared internal state includes unpacked sign/exponent/coefficient fields, `UINT128` coefficient buffers, `UINT256` products `P256`/`fstar`, and several lookup tables: `nr_digits`, `midpoint64`, `midpoint128`, `ten2mk128`, `maskhigh128`, and `shiftright128`.

## Control flow
All variants start with the same front-end: handle NaNs/infinities, canonicalize malformed encodings to zero, preserve signed zero with a preferred exponent, estimate the coefficient’s decimal digit count from its bit length, and detect already-integral values when the unbiased exponent is nonnegative. For non-integral values they compute how many decimal digits must be removed and then use reciprocal multiplication by `10^-k` to truncate or round. The exact variant dispatches on the active rounding mode and raises `INEXACT_EXCEPTION` whenever discarded digits are nonzero. The fixed-mode helpers inline the specific policy instead of consulting `rnd_mode`, but they reuse the same product/shift/fraction analysis to detect midpoint cases and build the rounded integer.

## Dependencies
The file includes `bid_internal.h` and depends on its type system, masks, exception flags, and wide arithmetic helpers. The rounding implementation relies on precomputed reciprocal tables and shift masks rather than generic division. It does not call the quantize or conversion code directly, but the algorithm parallels them closely.

## Integration points
These routines provide the runtime implementation for decimal-to-integral operations visible to compiler-generated code and other libbid helpers. Their flag behavior, especially in the `exact` variant, has to match the runtime’s broader exception semantics. The same canonicalization and coefficient-width assumptions also tie this file to the rest of the decimal128 arithmetic layer.

## Risks
This file has substantial duplication: each fixed-mode function restates much of the logic in `bid128_round_integral_exact` with small policy changes. That makes maintenance error-prone, especially for midpoint handling and exactness detection. The reciprocal-multiply truncation path is also subtle, because exactness is inferred from the discarded fraction stored across 128- and 256-bit temporaries.

## Test/build signals
The build surface is a core runtime file guarded by `BID_128RES` and `BID128_FUNCTION_ARG*` macros, with no local tests. Strong regression signals would include exact integers, signed zeros, large negative exponents that round directly to zero or one, midpoint values under each rounding policy, and consistency between the explicit fixed-mode helpers and the corresponding `exact` behavior under the same runtime rounding mode.
