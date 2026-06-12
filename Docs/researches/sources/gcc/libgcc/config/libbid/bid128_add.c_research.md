# Research: sources/gcc/libgcc/config/libbid/bid128_add.c

## Purpose

This file implements decimal BID addition and subtraction entry points for mixed-width and 128-bit operands in GCC's `libbid` runtime. It contains thin wrappers for `bid64`/`bid128` combinations, a fused-multiply-add based path for `bid64` results, the full `bid128_add` arithmetic engine, and a subtraction path that reduces subtraction to sign-flipped addition.

## Important APIs/Data Structures

- `bid64dq_add`, `bid64qd_add`, `bid64qq_add`: mixed and widened add wrappers that return a decimal64 result after converting `UINT64` operands to `UINT128` and delegating to `bid64qqq_fma`.
- `bid128dd_add`, `bid128dq_add`, `bid128qd_add`: mixed-width add wrappers that convert decimal64 inputs with `bid64_to_bid128` and then call `bid128_add`.
- `bid64dq_sub`, `bid64qd_sub`, `bid64qq_sub`, `bid128dd_sub`, `bid128dq_sub`, `bid128qd_sub`: subtraction wrappers. The 64-bit path flips the sign of `y` and reuses `bid64qqq_fma`; the 128-bit path delegates to `bid128_sub`.
- `bid128_add`: the main decimal128 addition routine. It handles special values, canonicalization, zero/preferred-exponent fast paths, exponent alignment, coefficient arithmetic, rounding, and exception signaling.
- `bid128_sub`: a thin helper that negates `y` unless it is NaN, then calls `bid128_add`.
- `UINT128`, `UINT192`, `UINT256`: multiword integer containers used for coefficients and intermediate products during exponent compensation and rounding.
- `BID_UI64DOUBLE`: helper union used to estimate bit length from IEEE binary64 exponent bits.
- Shared tables/macros from `bid_internal.h`: `MASK_*`, `P34`, `EXP_P1`, `EXP_MAX_P1`, `ten2k64`, `ten2k128`, `midpoint64`, `midpoint128`, `nr_digits`, `BID_SWAP128`, `BID_RETURN`, and multiword multiplication helpers.

## Control Flow

The file starts with ABI variants gated by `DECIMAL_CALL_BY_REFERENCE` and `DECIMAL_GLOBAL_ROUNDING`. Each wrapper normalizes call style, converts any `UINT64` decimal operands to `UINT128`, and forwards to either the fused-multiply-add helper or the full decimal128 adder.

`bid64qq_add` builds a decimal128 constant representing `1` and computes `x + y` as `fma(1, x, y)` through `bid64qqq_fma`. `bid64qq_sub` uses the same mechanism after toggling `y`'s sign bit for non-NaN inputs.

`bid128_add` is the core routine:

- It byte-swaps operands into the library's working word order, then extracts sign bits.
- It handles specials first. NaNs are quieted, non-canonical NaN payloads are trimmed, signaling NaNs raise `INVALID_EXCEPTION`, and opposite-signed infinities produce an indefinite quiet NaN.
- It unpacks coefficients and biased exponents, treating non-canonical encodings as zero.
- It has dedicated zero paths. Zero-plus-zero returns a preferred-exponent zero, with sign chosen by operand signs and rounding mode. Zero-plus-nonzero may rescale the nonzero operand toward the smaller exponent when representable.
- For nonzero finite operands it orders operands by exponent, estimates decimal digit counts from bit counts using `nr_digits`, and computes `delta = adjusted_exponent(x) - adjusted_exponent(y)`.
- Large `delta` paths avoid full addition by proving the smaller operand is below one ulp or around half an ulp of the larger operand. Those branches perform direct rounding adjustments, may rescale the larger coefficient to 34 digits, and set `INEXACT_EXCEPTION` and sometimes `OVERFLOW_EXCEPTION`.
- Smaller `delta` paths multiply coefficients by powers of ten using `ten2k64`/`ten2k128`, form aligned sums or differences depending on sign, then round back to the decimal128 precision limit. Midpoint classification uses `halfulp64`, `halfulp128`, `midpoint64`, `midpoint128`, and multiword remainders.
- The result is assembled from sign, exponent, and coefficient, swapped back, and returned.

`bid128_sub` stays intentionally small: if `y` is not NaN it flips the sign bit, then forwards to `bid128_add`. That keeps subtraction behavior aligned with addition's special-case, rounding, and exception logic.

## Dependencies

- `bid_internal.h` is the central dependency. It provides type definitions, encoding masks, rounding/exception macros, endian helpers, power-of-ten tables, digit-count thresholds, and multiplication primitives.
- `bid64_to_bid128` is required for mixed-width wrappers.
- `bid64qqq_fma` is the implementation hook for decimal64 add/sub wrappers.
- Internal helpers/macros such as `__mul_64x64_to_128MACH`, `__mul_128x64_to_128`, `__mul_64x128_to_192`, and `__mul_128x128_to_256` are critical for exponent compensation and rounding.

## Integration Points

- This file is part of the libbid decimal runtime used by GCC/libgcc to support IEEE 754 decimal floating-point operations.
- The mixed-width wrapper names suggest it plugs into compiler-generated helper calls for combinations of decimal64 and decimal128 arithmetic.
- Exception propagation is integrated through `_EXC_FLAGS_PARAM` and the `*pfpsf` flag word rather than local error returns.
- Rounding behavior is integrated through `_RND_MODE_PARAM`/`rnd_mode`, allowing the same code to serve different IEEE rounding modes under runtime or global configuration.

## Risks

- `bid128_add` is dense and heavily branchy. Small edits can easily break canonicalization, preferred exponent selection, or midpoint rounding behavior.
- The implementation relies on precomputed thresholds and powers-of-ten tables. Table/index mismatches would silently corrupt results.
- Several paths use bit-length estimation via binary64 conversion. That is deliberate and optimized, but it is subtle and sensitive to assumptions about exact representability of the inspected chunks.
- Subtraction is implemented via sign inversion plus addition. That is correct for normal operands, but any change to NaN or sign handling in `bid128_add` directly affects subtraction semantics.
- Overflow and inexact signaling is spread across many branches, so regression risk is high for any cleanup that tries to “simplify” duplicated rounding code.

## Test/Build Signals

- The file is self-contained C in the libgcc/libbid tree and includes only `bid_internal.h`, which is a strong signal that it is built as part of the decimal runtime rather than as a standalone unit.
- Explicit handling exists for `INVALID_EXCEPTION`, `INEXACT_EXCEPTION`, and `OVERFLOW_EXCEPTION`; there were no active `UNDERFLOW_EXCEPTION` sites in this file during inspection.
- The presence of both by-reference and by-value ABI variants indicates build-time configuration coverage matters. Tests should exercise both mixed-width wrappers and the core `bid128_add`/`bid128_sub` paths under multiple rounding modes.
- High-value regression targets are: NaN/infinity combinations, non-canonical encodings treated as zero, zero with differing exponents/signs, extreme exponent gaps, midpoint rounding cases, and overflow-to-infinity behavior.
