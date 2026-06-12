# Research: sources/gcc/libgcc/config/libbid/bid128_compare.c

## Purpose

This file implements the decimal128 comparison helpers for the BID encoding in libbid. It covers equality, ordering, unordered checks, negated predicates, and both quiet and signaling comparison families used to realize IEEE 754 decimal comparison semantics.

## Important APIs/Data Structures

- Quiet comparison entry points:
  - `bid128_quiet_equal`
  - `bid128_quiet_greater`, `bid128_quiet_greater_equal`, `bid128_quiet_greater_unordered`
  - `bid128_quiet_less`, `bid128_quiet_less_equal`, `bid128_quiet_less_unordered`
  - `bid128_quiet_not_equal`, `bid128_quiet_not_greater`, `bid128_quiet_not_less`
  - `bid128_quiet_ordered`, `bid128_quiet_unordered`
- Signaling comparison entry points:
  - `bid128_signaling_greater`, `bid128_signaling_greater_equal`, `bid128_signaling_greater_unordered`
  - `bid128_signaling_less`, `bid128_signaling_less_equal`, `bid128_signaling_less_unordered`
  - `bid128_signaling_not_greater`, `bid128_signaling_not_less`
- All functions are emitted through `BID128_FUNCTION_ARG2_NORND_CUSTOMRESTYPE(int, ...)`, which standardizes the ABI for two-operand, no-rounding, integer-return predicates with exception-flag access.
- Core data structures:
  - `UINT128 sig_x`, `sig_y` for extracted significands.
  - `UINT192` and `UINT256` temporaries for exponent-compensated comparisons.
  - Boolean-ish `char` flags for zero and non-canonical detection.
- Shared constants/helpers:
  - `MASK_NAN`, `MASK_SNAN`, `MASK_INF`, `MASK_SIGN`
  - `ten2k64`, `ten2k128`
  - `__mul_64x128_to_192`, `__mul_64x128_to192`, `__mul_128x128_to_256`
  - `INVALID_EXCEPTION`, `BID_RETURN`, and `SWAP`.

## Control Flow

The file repeats a common comparison skeleton across predicate variants, with differences mostly in NaN return policy and the final truth condition.

The common sequence is:

- Check NaNs first. Quiet predicates generally return `0` for unordered results except the explicit unordered/not-equal flavors; signaling NaN inputs set `INVALID_EXCEPTION`. Signaling predicate families also treat quiet NaNs as invalid for ordered comparisons.
- Fast-path exact bitwise equality when the encodings match and the predicate semantics allow it.
- Handle infinities before finite decoding. Positive and negative infinity branches short-circuit based on the requested predicate.
- Decode significand and exponent from BID fields, then test canonicality. Encodings outside the decimal128 canonical coefficient range or with forbidden top-bit patterns are treated as zero.
- Normalize zero behavior. The code explicitly enforces IEEE properties that `+0 == -0` and zero values compare independent of exponent.
- Resolve opposite-sign cases without exponent compensation.
- If exponents match, compare significands directly.
- If exponent/significand ordering already decides the result, return early.
- Otherwise compensate the operand with the smaller exponent by multiplying its significand by `10^diff` using `ten2k64` for `diff <= 19` or `ten2k128` plus a 256-bit product for larger gaps up to 33.
- Compare the compensated multiword product against the other significand and invert the sense when both operands are negative.

`bid128_quiet_equal` is slightly different from the ordering predicates: it swaps operands so the larger exponent is in `y`, rejects exponent gaps greater than 33 immediately, and then checks whether scaling the smaller-exponent significand exactly matches the larger one.

The `ordered` and `unordered` helpers are simpler wrappers over the NaN test itself: they mainly report whether either operand is NaN and whether invalid should be raised for signaling NaNs.

## Dependencies

- `bid_internal.h` supplies all type definitions, masks, exception flags, power-of-ten tables, and multiword arithmetic helpers.
- The comparison logic depends on shared multiplication primitives for exact decimal exponent alignment rather than converting through another representation.
- Macro-generated function declarations are an important dependency because they hide ABI details and access to the floating-point status flags.

## Integration Points

- These helpers are part of libbid’s public/internal runtime surface for compiler-emitted decimal128 comparisons.
- Frontends or runtime lowering code can select among quiet vs signaling and ordered vs unordered predicates to implement language operators and IEEE intrinsics precisely.
- Exception signaling integrates with the runtime floating-point status word through `*pfpsf`, not through special return codes.
- Because the file never rounds values, it complements arithmetic files such as `bid128_add.c` rather than sharing arithmetic result construction logic with them.

## Risks

- The file contains many near-duplicate predicate bodies. That duplication preserves explicit IEEE semantics, but it creates maintenance risk: a bug fix in one predicate can be missed in a sibling variant.
- Comparison correctness depends on treating non-canonical encodings as zero. Any inconsistency with arithmetic files on canonicalization rules would create hard-to-debug semantic mismatches.
- Sign inversion logic is encoded via XOR-like boolean expressions at the final comparison sites. Those expressions are compact but easy to misread and easy to break during refactoring.
- There are two similar helper names in use, `__mul_64x128_to_192` and `__mul_64x128_to192`, implying macro/platform variation. Build portability depends on those spellings being provided consistently by `bid_internal.h`.
- Exponent-gap shortcuts (`diff > 33`) are mathematically justified by decimal128 precision bounds, but they are exactly the sort of invariant that can be lost if constants are changed without understanding the format limits.

## Test/Build Signals

- The file is a pure predicate implementation with no rounding-mode dependency, which is consistent with the `NORND` macro family used to define the functions.
- `INVALID_EXCEPTION` handling is present throughout NaN paths, especially to distinguish signaling behavior; no overflow/underflow/inexact signaling is expected here.
- Build integration appears to rely entirely on libbid headers/macros, so successful compilation depends on the macro environment supplying the function-definition wrappers and multiplication helpers.
- High-value tests should cover every predicate family with: quiet NaNs, signaling NaNs, signed zeros with different exponents, positive/negative infinities, equal values with different exponents, canonical vs non-canonical zero encodings, and exponent gaps just below and above 19 and 33 to exercise both compensation widths and shortcut exits.
