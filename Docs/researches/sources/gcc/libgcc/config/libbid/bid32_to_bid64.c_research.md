# Research: sources/gcc/libgcc/config/libbid/bid32_to_bid64.c

## Purpose
This file implements decimal format conversion between 32-bit and 64-bit BID encodings. It provides `bid32_to_bid64` for widening a BID32 operand into BID64 without rounding and `bid64_to_bid32` for narrowing a BID64 operand into BID32 with decimal rounding, exponent rebiasing, and exception reporting.

## Important APIs/Data Structures
- `bid32_to_bid64(UINT32 x)`: converts a BID32 payload into BID64 form.
- `bid64_to_bid32(UINT64 x, ...)`: converts BID64 back to BID32 under the active decimal rounding mode.
- `unpack_BID32` and `unpack_BID64`: decode sign, biased exponent, coefficient, and classify specials.
- `very_fast_get_BID64_small_mantissa` and `get_BID32`: rebuild canonical BID encodings after conversion.
- `UINT128 Q`: temporary used for reciprocal-based division by powers of ten during narrowing.
- Lookup tables and helpers: `estimate_decimal_digits`, `power10_index_binexp`, `round_const_table`, `reciprocals10_64`, `short_recip_scale`.

## Control Flow
`bid32_to_bid64` first unpacks the BID32 operand. If the operand is NaN, infinity, or zero, it returns a repacked special-case result and raises `INVALID_EXCEPTION` for signaling NaNs. Finite nonzero values take the fast path: the exponent is rebased from BID32 bias to BID64 bias and the coefficient is forwarded directly into `very_fast_get_BID64_small_mantissa`.

`bid64_to_bid32` does more work because narrowing may require rounding. It unpacks the BID64 source, canonicalizes specials, rebiases the exponent toward BID32 range, and then checks whether the coefficient exceeds 7 decimal digits. Oversized coefficients are rounded by estimating decimal digit count from a binary exponent, adding a rounding constant selected from `round_const_table`, multiplying by a reciprocal of `10^k`, and shifting the high half of the 128-bit product. Tie handling and exactness tests depend on compile-time IEEE rounding configuration and may set `INEXACT_EXCEPTION` or `UNDERFLOW_EXCEPTION`. The final coefficient and rebased exponent are packed through `get_BID32`.

## Dependencies
- Internal BID runtime support from `bid_internal.h`.
- Shared decimal tables for powers of ten, reciprocal scaling, and digit estimation.
- Status flag helpers such as `__set_status_flags`.
- Multiword arithmetic helpers such as `__mul_64x64_to_128` and `__add_carry_out`.

## Integration Points
This file is part of the libbid conversion layer that lets other decimal runtime code move values between BID32 and BID64 formats while preserving IEEE 754 status behavior. The repacking helpers and lookup tables are shared with arithmetic code, so changes here affect how narrowed or widened values interact with later add/mul/div operations.

## Risks
- Narrowing relies on reciprocal tables and shift counts; any table mismatch would silently misround coefficients.
- Special-value repacking uses manual bit manipulation, so non-canonical NaN payload handling is easy to break.
- Underflow/exactness logic is split across compile-time rounding-mode branches, which increases the chance of behavior skew between build configurations.

## Test/Build Signals
- The file includes only `bid_internal.h`, so it builds inside the shared libbid support environment rather than standalone.
- Conversion correctness should be validated with BID32/BID64 round-trip tests, especially around signaling NaNs, subnormal/underflow boundaries, and half-way rounding cases.
- The presence of `SET_STATUS_FLAGS` branches indicates tests should inspect exception flags, not just result bits.
