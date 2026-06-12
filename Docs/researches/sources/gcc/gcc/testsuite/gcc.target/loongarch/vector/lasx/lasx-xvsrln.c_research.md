# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrln.c

## Purpose
This file tests narrowing logical right shifts. It verifies that wider source lanes are shifted right logically and then packed into narrower destination lanes in the expected order.

## Important APIs/Data Structures
- `__m256i`: the vector type used for all active test data.
- `__lasx_xvsrln_b_h`: logical right shift and narrow from halfword to byte.
- `__lasx_xvsrln_h_w`: logical right shift and narrow from word to halfword.
- `__lasx_xvsrln_w_d`: logical right shift and narrow from doubleword to word.
- `ASSERTEQ_64(__LINE__, expected, actual)`.

## Control Flow
`main` is a flat run of independent cases. Each case initializes `op0`, `op1`, and the expected packed result, calls one narrowing logical shift intrinsic, and checks equality.

The case selection emphasizes:
- all-zero baselines,
- all-ones and near-boundary values to demonstrate logical zero-fill before narrowing,
- mixed nonzero input vectors that also validate output lane packing,
- reuse of the same width pair across different data shapes to catch corner-case narrowing bugs.

## Dependencies
- DejaGNU options: `-mlasx -w -fno-strict-aliasing`.
- `../simd_correctness_check.h`.
- `<lasxintrin.h>`.

## Integration Points
This file occupies the logical/narrowing quadrant of the local shift-test matrix. It complements `lasx-xvsrlni.c` for immediate counts and `lasx-xvsrarn.c` for arithmetic narrowing semantics. That makes it useful when triaging whether a failure is caused by narrowing in general or by sign-sensitive arithmetic behavior specifically.

## Risks
- Packing order and source-lane selection are only encoded in expected values, so semantic intent is implicit.
- The file does not comment on saturation, truncation, or masking rules; it relies entirely on expected bit patterns to define correctness.
- As elsewhere in this group, `-fno-strict-aliasing` is carrying the vector initialization technique.
- Manual case maintenance is error-prone because the expected result must reflect both shift and narrowing transformations.

## Test/Build Signals
- Successful compilation confirms LASX narrowing logical shift builtins are available.
- Each passing `ASSERTEQ_64` validates both logical right shift behavior and the final packed narrower-lane layout.
- Failures are localized by source line, which helps distinguish `b_h`, `h_w`, and `w_d` regressions quickly.
