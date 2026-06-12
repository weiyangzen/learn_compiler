# Research: sources/gcc/libgcc/config/libbid/bid64_minmax.c

## Purpose
This file implements BID64 min/max selection routines for both ordinary numeric order and magnitude-based order. It provides `minnum`, `maxnum`, and their `_mag` variants with NaN handling and canonicalization rules specific to BID64.

## Important APIs/Data Structures
- `bid64_minnum`, `bid64_maxnum`: choose the numerically smaller or larger operand.
- `bid64_minnum_mag`, `bid64_maxnum_mag`: choose by absolute magnitude, with sign-based tie handling.
- `mult_factor[16]`: powers of ten used to compensate significands across small exponent deltas.
- `UINT128 sig_n_prime`: compensated-significand temporary for redundant-representation comparisons.
- BID masks from `bid_internal.h` for NaN, infinity, sign, steering bits, and significand extraction.

## Control Flow
Each routine starts by canonicalizing both inputs manually. NaNs have their payload bits cleaned, infinities are reduced to sign-plus-infinity form, and non-canonical finite encodings are treated as zero-like values by clearing their coefficient. After canonicalization, the functions resolve NaN cases first, quieting signaling NaNs and preferring the numeric operand when only one side is NaN.

If both operands are finite, the code handles exact bit equality, infinities, zeros, opposite signs, and straightforward significand/exponent dominance. When neither operand clearly wins, exponent differences larger than 15 decide the result immediately because compensation cannot bridge that gap. Otherwise the lower-exponent significand is multiplied by `10^k` with `mult_factor`, producing a 128-bit compensated value for final comparison.

The `_mag` variants ignore sign for ordering except in equal-magnitude tie cases, where the implementation falls back to a deterministic signed choice consistent with the library’s min/max semantics. The numeric variants instead use sign as part of ordinary ordering.

## Dependencies
- `bid_internal.h` for masks, 128-bit multiply helpers, and exception flag support.
- `__mul_64x64_to_128MACH` for compensated-significand scaling.
- No other headers are required.

## Integration Points
These routines provide the runtime’s BID64 minimum/maximum selection behavior and are natural companions to the comparison functions in `bid64_compare.c`. They likely back public decimal min/max operations and any reduction logic that must choose a representative operand rather than a boolean relation.

## Risks
- The file duplicates canonicalization and comparison structure across four entry points, so semantic drift between numeric and magnitude variants is a maintenance risk.
- Signaling-NaN behavior and payload quieting are implemented inline and must stay aligned with the rest of libbid.
- Equal-value tie behavior returns one operand or the other depending on sign-specific rules; that choice is subtle and easy to change accidentally.

## Test/Build Signals
- Build requirements are simple because the file only includes `bid_internal.h`.
- Tests should cover quiet/signaling NaNs, infinities, signed zeros, non-canonical encodings treated as zero, and exponent-compensation cases where two distinct encodings represent the same value.
- Magnitude variants need dedicated tie tests to confirm which signed operand is returned.
