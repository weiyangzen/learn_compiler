# Research: sources/gcc/libgcc/config/libbid/bid128_noncomp.c

## Purpose
This file collects non-arithmetic decimal128 operations: classification predicates, sign/copy helpers, total ordering, quantum comparison, and radix reporting. It is the library’s main implementation of IEEE 754 non-computational behavior for BID decimal128 values.

## Important APIs/data structures
The exported APIs are `bid128_isSigned`, `bid128_isNormal`, `bid128_isSubnormal`, `bid128_isFinite`, `bid128_isZero`, `bid128_isInf`, `bid128_isSignaling`, `bid128_isCanonical`, `bid128_isNaN`, `bid128_copy`, `bid128_negate`, `bid128_abs`, `bid128_copySign`, `bid128_class`, `bid128_sameQuantum`, `bid128_totalOrder`, `bid128_totalOrderMag`, and `bid128_radix`. The file uses `UINT128`, `UINT192`, and `UINT256` temporaries, the `class_t` classification enum, and many bit masks from `bid_internal.h`.

## Control flow
The simple predicates are direct bit tests with occasional canonicalization checks. `isNormal` and `isSubnormal` unpack the coefficient, reject special/non-canonical values, estimate the decimal digit count from binary length via `nr_digits`, compute the unbiased exponent, and compare `exp + q` against the normal/subnormal boundary. `bid128_class` applies the same decoding pipeline and returns one of the IEEE classes. `sameQuantum` compares decoded exponents, with special handling so both-NaN and both-infinity return true. `totalOrder` and `totalOrderMag` are the heavyweights: they implement the IEEE total ordering relation through a long case split over NaN sign/payload/type, sign differences, infinities, zero encodings, redundant representations, and compensated significand comparison using powers-of-ten scaling.

## Dependencies
The file depends on `bid_internal.h` for masks, swap/return macros, classification enums, digit tables, and wide multiply helpers such as `__mul_64x128_to_192` and `__mul_128x128_to_256`. It does not call out to arithmetic cores, but it shares canonicalization constants and comparison strategy with the arithmetic and min/max files. Most logic is self-contained in this translation unit.

## Integration points
This file provides the semantic backbone used by higher-level decimal operations and by GCC-generated runtime calls that need classification or ordering without performing arithmetic. In particular, `totalOrder` and `sameQuantum` underpin standards-compliant comparisons and sorting behaviors, and their canonicalization rules must remain consistent with `bid128_minmax.c`, `bid128_next.c`, and string conversion.

## Risks
The file contains a large amount of manually replicated canonicalization code and several very long decision trees. The highest risk is behavioral divergence between related routines, especially `isNormal` vs. `isSubnormal`, and `totalOrder` vs. `totalOrderMag`. Another risk is that IEEE NaN ordering rules are encoded imperatively with many sign/type/payload inversions, which makes small edits easy to get wrong.

## Test/build signals
The file includes only `bid_internal.h` and has no standalone assertions or tests. That suggests validation is expected to come from libbid’s broader runtime tests. Important regression signals would include canonical vs. non-canonical encodings, NaN payload ordering, signed zero ordering, subnormal boundaries, and agreement between `class`, predicate helpers, and `totalOrder`.
