# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvslei-1.c

## Purpose
This file tests the immediate-form signed less-than-or-equal LASX intrinsics. Instead of comparing two vectors, it compares each lane in one vector against a compile-time immediate and validates the returned mask vector.

## Important APIs and data structures
- `__lasx_xvslei_b`, `__lasx_xvslei_h`, `__lasx_xvslei_w`, `__lasx_xvslei_d`: signed immediate compare intrinsics under test.
- `__m256i`: carrier for source lanes, output lanes, and expected mask lanes.
- `ASSERTEQ_64(__LINE__, expected, actual)`: the single correctness check primitive.

This file is notable for using both positive and negative immediates, which is important because signed immediate handling is part of the contract being tested.

## Control flow
The logic is a linear case list inside `main()`:
- assign a vector to `__m256i_op0`;
- assign the expected mask vector;
- invoke one `__lasx_xvslei_*` with a literal immediate;
- validate using `ASSERTEQ_64`.

The cases are grouped by lane width:
- signed byte immediates first;
- then signed halfword immediates;
- then signed word immediates;
- then signed doubleword immediates.

The chosen immediates cover zeros, small positives, and several negatives such as `-3`, `-11`, `-14`, and `-15`, making this file a good regression target for immediate sign handling.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

The file also includes unused template locals, consistent with neighboring LASX tests.

## Integration points
This source integrates into GCC's LASX testsuite as the signed immediate compare coverage for `xvslei`. It exercises:
- intrinsic overload resolution by width;
- constant immediate acceptance at compile time;
- compare-mask generation for signed lanes against immediates.

It pairs conceptually with `lasx-xvslei-2.c`, which covers the unsigned immediate variants.

## Risks
- Reviewers must infer immediate-range expectations from examples; the file does not document the architectural immediate encoding limits.
- The same low-level store style used elsewhere makes it harder to see lane-by-lane intent without decoding constants.
- Coverage is broad across signs and widths but still finite; untested immediate boundaries may remain.
- Because only runtime values are checked, malformed lowering that accidentally preserves value behavior in tested cases could still slip through in other cases.

## Test/build signals
- Positive signal: signed immediates of both signs are intentionally exercised.
- Positive signal: all four signed width variants are covered.
- Build signal: the file must compile with `-mlasx`, which implicitly checks that the immediate-form intrinsics are accepted.
- Runtime signal: every case is guarded by `ASSERTEQ_64`, and success falls through to `return 0`.
