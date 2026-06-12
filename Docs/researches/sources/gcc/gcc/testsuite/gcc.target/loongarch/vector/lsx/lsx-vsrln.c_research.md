# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsrln.c

## Purpose
This file validates LSX variable-count logical right shift with narrowing. It covers `__lsx_vsrln_b_h`, `__lsx_vsrln_h_w`, and `__lsx_vsrln_w_d`, checking that wider lanes are shifted right logically using per-lane counts and then packed into narrower result lanes.

## Important APIs/data structures
- `__m128i`: wide source vectors, count vectors, outputs, and expected narrowed outputs.
- `__lsx_vsrln_b_h`, `__lsx_vsrln_h_w`, `__lsx_vsrln_w_d`: variable logical-right-shift-and-narrow intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validation macro.
- The expected low-half packing pattern is an important structural detail visible across many cases.

## Control flow
`main` is a serial set of hand-authored vectors. Each case fills `op0`, `op1`, and `result`, runs one `vsrln*` intrinsic, and checks the outcome. The cases focus on zero-fill behavior after narrowing, which is why all-ones inputs sometimes produce small positive packed outputs rather than sign-extended values. Mixed count vectors and sparse outputs help prove both lane-wise shifting and narrowing layout.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- GCC dejagnu options `-mlsx -w -fno-strict-aliasing`

## Integration points
This file is the logical, variable-count, non-rounding narrowing counterpart to `vsran.c`. It tests a backend path where GCC must honor unsigned shift semantics before narrowing and packing. That makes it useful for separating signedness bugs from packing bugs when debugging the LSX right-shift family.

## Risks
- Narrowed outputs are difficult to decode without tracing lane widths manually.
- The logical-versus-arithmetic distinction matters a lot here; reusing expectations from signed files would be wrong but superficially plausible.
- Some cases have many zero lanes, which can hide subtle placement errors.
- The file does not document count masking behavior explicitly, even though several cases probe large shift counts.

## Test/build signals
- Positive signal: successful LSX compilation confirms the narrowing logical-shift intrinsics are available.
- Positive signal: passing assertions show correct zero-fill semantics and packing for the tested vectors.
- Negative signal: failures usually indicate either wrong signedness before narrowing or wrong packed-lane placement.
- Comparative signal: this file should diverge from `vsran.c` precisely on cases where signed arithmetic fill would have changed high bits before narrowing.
