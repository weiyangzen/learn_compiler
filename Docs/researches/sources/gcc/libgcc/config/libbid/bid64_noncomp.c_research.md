# Research: sources/gcc/libgcc/config/libbid/bid64_noncomp.c

## Purpose
This file implements the BID decimal64 non-computational operations: sign and classification predicates, sign-manipulation helpers, quantum comparison, total ordering, and radix reporting. It is the decimal64 counterpart to the heavier arithmetic code and provides IEEE 754 behavior without changing numeric value.

## Important APIs/data structures
The exported entry points are `bid64_isSigned`, `bid64_isNormal`, `bid64_isSubnormal`, `bid64_isFinite`, `bid64_isZero`, `bid64_isInf`, `bid64_isSignaling`, `bid64_isCanonical`, `bid64_isNaN`, `bid64_copy`, `bid64_negate`, `bid64_abs`, `bid64_copySign`, `bid64_class`, `bid64_sameQuantum`, `bid64_totalOrder`, `bid64_totalOrderMag`, and `bid64_radix`. The file relies on mask constants such as `MASK_SIGN`, `MASK_INF`, `MASK_NAN`, steering-bit masks, the `class_t` enum, `UINT128` temporaries for compensated comparisons, and a local `mult_factor[16]` table for powers of ten used when detecting subnormals and redundant encodings.

## Control flow
The small predicates are mostly direct bit tests with canonicality adjustments for steering-bit encodings. `bid64_isNormal`, `bid64_isSubnormal`, and `bid64_class` decode exponent and significand, reject special or non-canonical values, and use `mult_factor[exp_x]` to determine whether a low-exponent finite value falls below the normal threshold. `bid64_sameQuantum` short-circuits NaN and infinity pairs, then compares decoded exponents. `bid64_totalOrder` and `bid64_totalOrderMag` contain the bulk of the logic: they implement IEEE total ordering through staged case analysis over NaNs, sign differences, infinities, zeros, redundant encodings, and compensated significand comparison after scaling one operand by up to 15 decimal powers.

## Dependencies
The file depends entirely on `bid_internal.h` for type definitions, masks, class enums, decimal packing conventions, and helpers such as `__mul_64x64_to_128MACH`. It does not call arithmetic kernels, but it shares the same encoding rules and canonicalization assumptions used across the rest of `libbid`.

## Integration points
These routines are used wherever the runtime needs classification or ordering semantics independent of arithmetic, including comparisons, min/max style operations, exception handling paths, and front-end generated helper calls. `bid64_totalOrder` and `bid64_totalOrderMag` in particular must stay aligned with comparison, next/previous, and string-conversion logic so canonical and non-canonical encodings are treated consistently across the library.

## Risks
The main risk is semantic drift across many hand-written case trees. The total-order routines encode NaN sign, signaling-vs-quiet ordering, payload comparisons, signed-zero ordering, and redundant representation compensation imperatively, so small edits can easily break IEEE edge cases. Another risk is duplication between `isNormal`, `isSubnormal`, and `class`, which all repeat similar decode and threshold logic.

## Test/build signals
The file has no local tests or assertions and only includes `bid_internal.h`, so confidence has to come from external libbid coverage. High-value regression signals are NaN payload ordering, signed zero ordering, canonical vs. non-canonical encodings, subnormal boundary behavior, and agreement among `class`, the predicate helpers, and total ordering.
