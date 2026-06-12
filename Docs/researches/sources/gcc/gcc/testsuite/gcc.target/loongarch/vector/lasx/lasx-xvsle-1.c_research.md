# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsle-1.c

## Purpose
This source verifies signed "vector less-than-or-equal" LASX intrinsics. It checks that signed comparisons on byte, halfword, word, and doubleword lanes produce the expected all-bits-set or all-bits-clear lane masks.

## Important APIs and data structures
- `__lasx_xvsle_b`, `__lasx_xvsle_h`, `__lasx_xvsle_w`, `__lasx_xvsle_d`: signed comparison intrinsics under test.
- `__m256i`: the vector storage used for operands, outputs, and expected mask results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: verifies that each compare returns the exact lane mask pattern.

The expected results reveal the usual compare-mask encoding style used by these tests: true lanes become `0xff`, `0xffff`, `0xffffffff`, or `0xffffffffffffffff` fragments depending on packing, while false lanes stay zero.

## Control flow
The file is organized as one `main()` containing a sequence of compare scenarios:
- write literal lane patterns into `__m256i_op0` and `__m256i_op1`;
- write the expected mask vector into `__m256i_result`;
- call the appropriate `__lasx_xvsle_*`;
- assert equality.

The flow is grouped by element width:
- many signed byte comparisons first;
- then signed halfword comparisons;
- then signed word comparisons;
- then signed doubleword comparisons.

There is no dynamic control flow. Coverage is achieved through varied signed inputs such as zero, negative values, mixed-sign vectors, boundary-like patterns, and identical operands.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGNU `dg-options` with `-mlasx -w -fno-strict-aliasing`

Like related files, it carries unused template locals for floating vector types and scalars.

## Integration points
The file plugs into GCC's LoongArch LASX target tests as the signed compare regression for `xvsle`. It tests:
- intrinsic name binding for four widths;
- compare result encoding used by later vector logic;
- execution on real LASX-enabled targets or emulation used by the testsuite.

This file pairs naturally with `lasx-xvsle-2.c`, which covers the unsigned forms.

## Risks
- Results are encoded as raw mask vectors, so maintainers need some familiarity with packed-lane truth encoding to review failures quickly.
- The source proves representative signed cases, not exhaustive range coverage.
- Because the file depends on literal bit patterns rather than descriptive helpers, intent for each case is implicit.
- Type-punned vector initialization is convenient but opaque.

## Test/build signals
- Positive signal: all four signed width variants are exercised.
- Positive signal: cases include mixed true/false lanes rather than only trivial all-true or all-false vectors.
- Positive signal: `-mlasx` makes the target requirement explicit.
- Missing signal: the source itself does not include expected assembly patterns; it is purely a runtime value test.
