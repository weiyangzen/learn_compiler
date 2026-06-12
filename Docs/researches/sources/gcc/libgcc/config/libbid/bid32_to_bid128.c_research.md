# Research: sources/gcc/libgcc/config/libbid/bid32_to_bid128.c

## Purpose
This file provides the bidirectional bridge between BID32 and BID128 formats. It widens a decimal32 BID value into decimal128 without rounding, and narrows decimal128 back to decimal32 with rounding, special-value preservation, and underflow/inexact reporting.

## Important APIs/data structures
- `bid32_to_bid128`
- `bid128_to_bid32`
- Key helper APIs referenced directly in this file:
  - `unpack_BID32`
  - `unpack_BID128_value`
  - `get_BID128_very_fast`
  - `get_BID32`
  - `__set_status_flags`
  - `__mul_64x128_low`
  - `__mul_128x128_full`
  - `__add_carry_out`
  - `__add_carry_in_out`
  - `__shr_128`
  - `__shr_128_long`
  - `__shl_128_long`
  - `__unsigned_compare_ge_128`
- Important data structures and tables:
  - `UINT128` intermediates such as `CX`, `Qh`, `Ql`, `Tmp`, `CX1`
  - `int_float` / `float`-based decimal-digit estimation
  - `power10_table_128`
  - `reciprocals10_128`
  - `round_const_table_128`
  - `estimate_decimal_digits`
  - `power10_index_binexp_128`
  - `recip_scale`
- Status and configuration constants:
  - `DECIMAL_EXPONENT_BIAS_128`
  - `DECIMAL_EXPONENT_BIAS_32`
  - `DECIMAL_MAX_EXPON_32`
  - `INVALID_EXCEPTION`
  - `INEXACT_EXCEPTION`
  - `UNDERFLOW_EXCEPTION`
  - `EXACT_STATUS`
  - conditional ABI support through `DECIMAL_CALL_BY_REFERENCE`

## Control flow
### `bid32_to_bid128`
1. Unpack the BID32 sign, exponent, and coefficient with `unpack_BID32`.
2. If unpacking reports a non-finite encoding:
   - Preserve NaN payload bits.
   - Raise `INVALID_EXCEPTION` for signaling NaNs when status tracking is enabled.
   - Rebuild the payload into BID128 space using `power10_table_128[27]` and payload-bit placement in the high word.
3. For finite values:
   - Place the 32-bit coefficient in a zero-extended `UINT128`.
   - Re-bias the exponent from decimal32 to decimal128.
   - Call `get_BID128_very_fast` to assemble the final BID128 result.

### `bid128_to_bid32`
1. Normalize calling convention differences for by-reference vs by-value builds.
2. Byte-swap with `BID_SWAP128`, then unpack with `unpack_BID128_value`.
3. If the input is special:
   - For NaN/infinity encodings, compress payload/sign information back into BID32 form.
   - Raise `INVALID_EXCEPTION` for signaling NaNs.
   - For zero, clamp the rebased exponent into the decimal32 exponent range and return signed zero.
4. For finite non-zero values:
   - If the coefficient exceeds the 7-digit decimal32 capacity, estimate excess digits from binary exponent data.
   - Adjust the exponent by the number of dropped digits.
   - Select an effective rounding mode, including sign-sensitive remapping for directed roundings.
   - Handle possible underflow by forcing additional digit removal or rounding-to-zero in deep subnormal cases.
   - Add a rounding constant from `round_const_table_128`.
   - Divide by `10^extra_digits` using reciprocal multiplication with `reciprocals10_128`.
   - Apply ties-to-even correction when the build configuration uses nearest-even.
   - Inspect the remainder to determine whether the conversion was exact, inexact, or underflowed.
5. Finish by calling `get_BID32` with the reduced coefficient and rebased exponent.

## Dependencies
- Direct include: `bid_internal.h` with `BID_128RES` defined before inclusion.
- Uses many low-level libbid helpers and tables from that header’s environment.
- Depends on compile-time configuration macros such as:
  - `DECIMAL_CALL_BY_REFERENCE`
  - `DECIMAL_GLOBAL_ROUNDING`
  - `IEEE_ROUND_NEAREST`
  - `IEEE_ROUND_NEAREST_TIES_AWAY`
  - `SET_STATUS_FLAGS`

## Integration points
- Connects the 32-bit and 128-bit BID decimal formats for both widening and narrowing conversions.
- `bid32_to_bid128` appears intended as a lossless promotion path for finite values.
- `bid128_to_bid32` is a canonical narrowing path that centralizes rounding, exception signaling, and subnormal handling before delegating final packing to `get_BID32`.
- The file integrates tightly with the runtime’s configurable calling conventions and rounding-mode plumbing, so it is part of the ABI-facing conversion layer rather than an isolated utility.

## Risks
- `bid128_to_bid32` is numerically dense and depends on many tables plus several compile-time rounding-mode branches; auditing it requires checking configuration-specific paths, not just the default one.
- Exactness detection is subtle. The code compares shifted remainder fragments against reciprocal tables to distinguish exact, midpoint, and inexact cases.
- Underflow behavior is coupled to exponent rebiasing and extra-digit computation. Small mistakes in `extra_digits` or exponent adjustment would affect both numeric result and status flags.
- The special-value path manually reconstructs NaN payload/sign bits, which is easy to break if upstream encoding conventions change.
- The widening and narrowing halves are asymmetric in complexity. It is easy for maintainers to assume the reverse path is equally simple when it is not.

## Test/build signals
- Build signal: this file is strongly configuration-sensitive because ABI shape and rounding behavior change under preprocessor control.
- High-value tests:
  - Finite exact BID32 values widened to BID128 and narrowed back.
  - sNaN vs qNaN preservation and invalid-flag behavior.
  - Zero with varying exponents and signs.
  - BID128 values with more than 7 significant digits to exercise `extra_digits`.
  - Values near decimal32 overflow/underflow boundaries.
  - Exact half-way cases under different rounding-mode configurations.
- Source signal: the explicit underflow and exactness bookkeeping indicates that tests need to verify status flags, not only packed numeric outputs.
