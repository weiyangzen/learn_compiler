# Research: sources/gcc/libgcc/config/libbid/bid128_quantize.c

## Purpose
This file implements `bid128_quantize`, which forces the left operand to have the exponent of the right operand while rounding as needed. It is the decimal128 quantization primitive used to match quantum/exponent without changing the numerical value more than required by rounding rules.

## Important APIs/data structures
The file exports a single entry point, `bid128_quantize`. It uses `UINT128` coefficients (`CX`, `CY`, `CR`, `CX2`), a `UINT256` temporary for reciprocal-multiply division, and unpacked sign/exponent fields from `unpack_BID128_value`. Supporting tables include `power10_table_128`, `estimate_decimal_digits`, `reciprocals10_128`, `recip_scale`, and `round_const_table_128`.

## Control flow
The function begins by unpacking both operands and immediately handling NaN/infinity cases, including invalid exceptions for unsupported quantization combinations such as finite-to-infinity. For ordinary inputs it computes the decimal digit count of `x`, the exponent difference `expon_diff`, and the resulting total digit count after exponent adjustment. If the rescaled coefficient still fits within 34 digits and `expon_diff >= 0`, it multiplies by a power of ten and repacks exactly. If digits must be discarded, it rounds by adding a mode-specific constant, multiplying by a reciprocal of `10^k`, shifting to extract the quotient, and conditionally repairing midpoint cases for round-to-nearest-even. If the requested exponent is so large that the result underflows to a rounded zero, it returns signed zero or one-unit results according to rounding mode. If the quantized coefficient would need more than 34 digits, it raises invalid and returns NaN.

## Dependencies
The code depends on `bid_internal.h` for unpack/pack helpers (`unpack_BID128_value`, `get_BID128_very_fast`), rounding-mode macros, exception flag helpers, and wide arithmetic intrinsics such as `__mul_128x128_to_256` and `__shr_128`. It also depends on several precomputed reciprocal and power-of-ten tables shared across libbid.

## Integration points
`bid128_quantize` sits at the boundary between arithmetic and formatting semantics because it enforces a specific exponent representation. Other decimal operations that need same-quantum results can build on it, and its invalid/inexact flag behavior must match the runtime’s interpretation of IEEE quantize. It also shares unpack/pack conventions with `scalb`, rounding-to-integral, and string parsing.

## Risks
The most delicate logic is the reciprocal-based rounding path. It combines mode remapping for negative operands, midpoint repair for nearest-even, and separate exactness detection rules per rounding mode. Any table mismatch or off-by-one shift would produce silently wrong quantized coefficients. Another risk is the asymmetry between special-case handling for `x` and `y`, which is correct but easy to break when refactoring.

## Test/build signals
The file is a single `BID128_FUNCTION_ARG2` body with no local tests, so its correctness depends on table integrity and runtime-level validation. High-value tests would include exponent increase/decrease cases, midpoint rounding, exact quantization, invalid finite-vs-infinity combinations, very small results that round to zero or one ulp, and large-coefficient cases that overflow the 34-digit limit.
