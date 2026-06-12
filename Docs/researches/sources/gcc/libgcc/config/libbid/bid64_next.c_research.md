# Research: sources/gcc/libgcc/config/libbid/bid64_next.c

## Purpose
This file implements the BID64 neighborhood operators `nextup`, `nextdown`, and `nextafter`. These routines move one representable decimal value toward positive infinity, negative infinity, or a target operand while preserving BID64 canonicalization and IEEE status behavior.

## Important APIs/Data Structures
- `bid64_nextup(UINT64 x, ...)`: returns the next representable BID64 greater than `x`.
- `bid64_nextdown(UINT64 x, ...)`: returns the next representable BID64 less than `x`.
- `bid64_nextafter(UINT64 x, UINT64 y, ...)`: steps from `x` toward `y`.
- `BID_UI64DOUBLE tmp1`: helper union used to estimate coefficient bit width.
- `nr_digits[]`, `ten2k64[]`, `MASK_*` constants: shared tables and masks used for significand-digit counting and zero padding.
- Comparison dependencies: `bid64_quiet_equal`, `bid64_quiet_greater`, `bid64_quiet_not_equal`.

## Control Flow
`bid64_nextup` and `bid64_nextdown` follow a similar structure. They first sanitize NaNs, quiet signaling NaNs while raising invalid, and map infinities to themselves or to the largest finite magnitude on the opposite side. Finite operands are unpacked manually from BID64 encoding, with non-canonical values treated as zero. Zero is converted to the signed minimum finite value in the requested direction.

For ordinary finite nonzero values, the code checks explicit boundary constants such as `+MAXFP`, `-MAXFP`, `+MINFP`, and `-MINFP`. Otherwise it estimates the number of decimal digits in the significand, pads the coefficient with trailing zeros until the exponent reaches the minimum or the significand reaches 16 digits, and then increments or decrements the coefficient by one ulp. If the coefficient crosses `10^16` or `10^15 - 1`, it renormalizes by adjusting both coefficient and exponent before repacking.

`bid64_nextafter` handles NaNs first, canonicalizes non-canonical finite `x`, and then uses `bid64_quiet_equal` plus `bid64_quiet_greater` to decide whether to return `x` with `y`’s sign, call `nextdown`, or call `nextup`. After stepping, it raises overflow if a finite input became infinite and raises underflow/inexact if the result moved into the subnormal interval `(−10^emin, 10^emin)` and differs from the original operand.

## Dependencies
- `bid_internal.h` for masks, shared tables, and status flags.
- Quiet comparison helpers from `bid64_compare.c`.
- Shared digit-count tables such as `nr_digits` and powers-of-ten tables such as `ten2k64`.

## Integration Points
This file is tightly coupled to the comparison implementation because `nextafter` delegates direction choice to quiet predicates. It provides the stepping primitives used by any decimal library routine that needs adjacent representable values, interval traversal, or ulp-based probing.

## Risks
- The implementation relies on hard-coded boundary constants for min/max finite values; any mismatch with the encoding definition would cause wrong edge transitions.
- Manual unpack/repack logic is duplicated between `nextup` and `nextdown`, increasing maintenance risk.
- `nextafter` temporarily saves and restores status flags around comparison calls, so changes to that bookkeeping could leak spurious exceptions.

## Test/Build Signals
- The file compiles against the shared BID runtime and implicitly depends on `bid64_compare.c` being available at link time.
- Tests should exercise NaNs, infinities, signed zeros, min/max finite boundaries, and `nextafter` transitions that trigger overflow or underflow flags.
- Because `nextafter` suppresses comparison-side flag changes, status tests should ensure only the final stepping semantics affect `pfpsf`.
