# Research: sources/gcc/libgcc/config/libbid/bid64_add.c

## Purpose
This file implements BID64 addition and subtraction. `bid64_sub` is a thin sign-flip wrapper over `bid64_add`, while `bid64_add` performs canonical unpacking, special-case propagation, exponent alignment, signed coefficient combination, normalization, rounding, and overflow/underflow-aware repacking.

## Important APIs/Data Structures
- `bid64_add(UINT64 x, UINT64 y, ...)`: main BID64 addition entry point.
- `bid64_sub(UINT64 x, UINT64 y, ...)`: subtracts by toggling the sign bit of `y` when `y` is not NaN.
- `unpack_BID64`: decodes sign, exponent, and coefficient and identifies zero/NaN/infinity.
- `very_fast_get_BID64`, `fast_get_BID64_check_OF`: fast and checked repacking helpers for final results.
- `UINT128 CA`, `CT`, `CT_new`: 128-bit temporaries used during reciprocal division and compensation.
- Tables/helpers: `power10_table_128`, `estimate_decimal_digits`, `estimate_bin_expon`, `round_const_table`, `reciprocals10_64`, `short_recip_scale`.

## Control Flow
The function starts by unpacking both inputs and handling NaNs, infinities, and zeros. Special handling follows IEEE-style rules: signaling NaNs raise invalid, opposite infinities produce NaN, and zeros preserve sign/exponent according to rounding rules.

Finite inputs are sorted so operand `a` has the larger exponent. The exponent difference drives the main algorithm split. When the exponent gap is very large, the code normalizes the dominant operand to a 16-digit coefficient, decides whether the smaller operand can affect the result, and may adjust the dominant coefficient by one ulp depending on rounding mode and sign interaction. When the gap is manageable and the scaled coefficient stays below the binary safety threshold, the code scales the larger-exponent operand by `10^diff`, applies operand signs to the integer coefficients, sums them in signed 64-bit space, and either packs directly or rounds 17-19 digit results back to 16 digits using reciprocal multiplication.

If scaling would overflow the fast path, the function enters a larger-coefficient compensation path. That path keeps a normalized 16-digit dominant coefficient, folds the smaller operand into a correction term near `10^16`, rounds that correction separately, and then merges it back into the dominant coefficient. Final exactness tests inspect remainders derived from reciprocal products before `fast_get_BID64_check_OF` emits the result.

## Dependencies
- `bid_internal.h` for BID constants, packing/unpacking helpers, and arithmetic macros.
- Shared reciprocal and power-of-ten tables for decimal alignment and rounding.
- Exception helpers gated by `SET_STATUS_FLAGS`.
- Compile-time rounding-mode feature macros such as `IEEE_ROUND_NEAREST`.

## Integration Points
`bid64_add` is a core arithmetic primitive used directly by callers and indirectly by fused operations. Its normalization and packing behavior define how BID64 sums interact with later comparisons, min/max selection, and `nextafter` stepping. `bid64_sub` exposes subtraction without duplicating arithmetic logic.

## Risks
- The code contains several algorithm branches keyed by exponent difference and binary magnitude estimates; boundary mistakes can produce wrong fast-path selection.
- Signed-coefficient arithmetic depends on careful two’s-complement transformations of `UINT64` values; this is easy to misread and fragile under refactoring.
- Rounding behavior is sensitive to compile-time IEEE mode defines, so behavior can diverge across builds if tests cover only one configuration.

## Test/Build Signals
- The file is self-contained aside from `bid_internal.h`, indicating it is compiled as a normal libbid arithmetic unit.
- Regression tests should target cancellation, very large exponent gaps, opposite-sign near-ties, and overflow/underflow boundaries.
- Because the implementation explicitly sets `INEXACT_EXCEPTION` and other flags, useful tests need to validate both packed results and status flags.
