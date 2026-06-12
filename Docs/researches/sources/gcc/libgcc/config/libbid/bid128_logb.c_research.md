# Research: sources/gcc/libgcc/config/libbid/bid128_logb.c

## Purpose
`bid128_logb.c` implements the BID128 `logb`-style exponent extraction operation. Given a finite nonzero decimal BID128 operand, it returns the adjusted exponent of the value as an `int`, effectively combining the stored exponent with the decimal digit length of the coefficient. Invalid encodings and non-finite inputs are rejected with the operation’s sentinel return value.

## Important APIs/Data Structures
- Public entry point:
  - `bid128_logb(x)`: returns an `int` rather than a BID payload.
- Core local variables:
  - `UINT128 CX` stores the unpacked coefficient.
  - `sign_x`, `exponent_x` capture decoded sign/exponent fields.
  - `int_float f64, fx` provide a quick binary-magnitude estimate for the coefficient.
  - `SINT64 D` is used for the threshold comparison against the estimated power of ten.
- External helpers/tables referenced:
  - `unpack_BID128_value`
  - `estimate_decimal_digits`
  - `power10_index_binexp_128`
  - `__set_status_flags` through the `SET_STATUS_FLAGS` path.

## Control Flow
1. Unpack the BID128 operand with `unpack_BID128_value`.
2. If unpacking fails, the function treats the operand as invalid for `logb` purposes:
   - it sets `INVALID_EXCEPTION` when status flags are enabled;
   - it returns `0x80000000` as the sentinel result.
3. For valid finite nonzero inputs, it estimates the coefficient’s binary exponent by converting the 128-bit coefficient to an approximate float-like magnitude using `2^64` scaling.
4. It looks up an estimated decimal digit count from `estimate_decimal_digits[bin_expon_cx]`.
5. It compares the coefficient against `power10_index_binexp_128[bin_expon_cx]` to decide whether the estimate needs to be incremented by one.
6. It computes the adjusted exponent as:
   - stored exponent
   - minus `DECIMAL_EXPONENT_BIAS_128`
   - minus `1`
   - plus the coefficient digit count.
7. That adjusted exponent is returned directly as the integer result.

The implementation is intentionally minimal: there is no complicated normalization or rounding phase because the operation only needs the adjusted exponent, not a reconstructed BID result.

## Dependencies
- Direct include:
  - `bid_internal.h`
- Depends on shared libbid unpacking and digit-estimation tables/macros.
- Uses the same coefficient layout assumptions as the rest of the BID128 runtime, so it is tightly bound to the library’s canonical internal representation.

## Integration Points
- Provides the decimal exponent-query primitive for BID128 values within the libbid runtime.
- Shares the same unpacking and exception-flag conventions as arithmetic operators, which keeps classification behavior aligned with the rest of the decimal library even though this function returns a plain integer.
- Any caller relying on IEEE-style invalid signaling for NaN/infinity/invalid input gets that behavior through the shared `pfpsf` flag path.

## Risks
- The function relies on approximate binary-to-decimal digit estimation plus a single threshold correction. If the table entries or comparison threshold are wrong, the returned adjusted exponent will be off by one.
- `unpack_BID128_value` failure is treated uniformly here; if upstream semantics distinguish NaN, infinity, or non-canonical zero differently for `logb`, this implementation would need coordinated changes.
- Because the return type is an `int` with a sentinel error value, callers must distinguish valid large negative exponents from the invalid marker correctly.

## Test/Build Signals
- Relevant compile-time branch:
  - `SET_STATUS_FLAGS`
- High-value tests:
  - finite coefficients just below and just above decimal power-of-ten boundaries to validate digit-count correction;
  - smallest and largest normal BID128 exponents;
  - zero, infinity, NaN, and non-canonical inputs to confirm invalid signaling and sentinel return behavior;
  - regression checks that compare `bid128_logb` against independently computed adjusted exponents from unpacked coefficient/exponent pairs.
