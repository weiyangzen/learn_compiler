# Research: sources/gcc/libgcc/config/libbid/bid64_compare.c

## Purpose
This file implements the BID64 comparison family. It provides quiet and signaling predicates for equality, ordering, relational comparisons, and unordered-aware variants, all on BID64-encoded decimal operands.

## Important APIs/Data Structures
- Quiet predicates: `bid64_quiet_equal`, `bid64_quiet_greater`, `bid64_quiet_greater_equal`, `bid64_quiet_greater_unordered`, `bid64_quiet_less`, `bid64_quiet_less_equal`, `bid64_quiet_less_unordered`, `bid64_quiet_not_equal`, `bid64_quiet_not_greater`, `bid64_quiet_not_less`, `bid64_quiet_ordered`, `bid64_quiet_unordered`.
- Signaling predicates: `bid64_signaling_greater`, `bid64_signaling_greater_equal`, `bid64_signaling_greater_unordered`, `bid64_signaling_less`, `bid64_signaling_less_equal`, `bid64_signaling_less_unordered`, `bid64_signaling_not_greater`, `bid64_signaling_not_less`.
- `mult_factor[16]`: cached powers of ten used to compensate significands when exponents differ by at most 15.
- `UINT128 sig_n_prime`: 128-bit temporary for compensated significand comparison.
- BID bit masks from `bid_internal.h`: `MASK_NAN`, `MASK_SNAN`, `MASK_INF`, `MASK_SIGN`, steering-bit and significand masks.

## Control Flow
Most predicates follow the same comparison skeleton. They first classify NaNs and choose either quiet unordered behavior or signaling invalid behavior depending on the entry point. Exact bit equality is then treated as a fast exit. Infinity cases are resolved next, with sign-aware handling for positive and negative infinity.

Finite values are unpacked manually from BID64 encoding rather than through `unpack_BID64`, because the compare logic also treats non-canonical encodings as zero-equivalent. The code normalizes zeros, discarding sign and exponent distinctions for zero comparisons. If signs differ after zero handling, the result is usually determined immediately.

For nonzero finite values with matching sign, the code uses redundant-representation logic: if the larger significand also has the larger exponent, the result is immediate; if exponents differ by more than 15, compensation cannot change the ordering. Otherwise it multiplies the lower-exponent significand by `10^k` using `mult_factor` and compares the 128-bit compensated value against the other significand. Equality predicates use this same mechanism to detect numerically equal but differently encoded values.

`bid64_quiet_ordered` and `bid64_quiet_unordered` are simpler wrappers that only classify NaN participation. Signaling forms mirror the quiet forms but raise `INVALID_EXCEPTION` on any NaN rather than only on signaling NaNs.

## Dependencies
- `bid_internal.h` for masks, 128-bit integer helpers, swap macros, and exception flag support.
- `__mul_64x64_to_128MACH` for compensated significand scaling.
- Shared floating-point temporary unions for quick binary exponent extraction in some branches.

## Integration Points
These predicates are used by higher-level decimal runtime code to implement comparisons, branch conditions, and library interfaces. `bid64_nextafter` in the listed subset directly calls quiet comparison helpers to choose `nextup` versus `nextdown`, so the ordering semantics here feed stepping behavior.

## Risks
- The file reimplements unpacking and canonicalization repeatedly across many near-duplicate functions; a subtle bug can be replicated across the whole comparison surface.
- Non-canonical values are treated as zero, which is correct for this encoding model but easy to forget when modifying the logic.
- Quiet versus signaling NaN semantics are the main behavioral distinction; accidental code sharing can blur that boundary.

## Test/Build Signals
- The large function family and repeated branch structure suggest a need for table-driven predicate tests covering NaNs, infinities, signed zeros, redundant encodings, and exponent compensation cases.
- No external headers beyond `bid_internal.h` are required, so build integration is straightforward inside libbid.
- Tests should confirm both boolean results and `INVALID_EXCEPTION` behavior for quiet vs signaling entry points.
