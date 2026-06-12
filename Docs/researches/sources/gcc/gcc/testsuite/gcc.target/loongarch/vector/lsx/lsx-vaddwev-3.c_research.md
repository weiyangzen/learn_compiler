# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vaddwev-3.c

## Purpose
This file is an LSX runtime correctness test for the "add widen even lanes" family of intrinsics. It verifies that GCC lowers unsigned widening adds on even-indexed lanes correctly across byte-to-halfword, halfword-to-word, word-to-doubleword, and doubleword-to-quadword forms.

## Important APIs and Data Structures
- `__lsx_vaddwev_h_bu_b`
- `__lsx_vaddwev_w_hu_h`
- `__lsx_vaddwev_d_wu_w`
- `__lsx_vaddwev_q_du_d`
- `__m128i` vectors used as raw 128-bit LSX inputs and expected outputs.
- `ASSERTEQ_64` from `simd_correctness_check.h`, which compares the produced vector against the expected one.

## Control Flow
`main` is a straight-line sequence of test cases. Each case writes literal 64-bit chunks into `__m128i_op0`, `__m128i_op1`, and `__m128i_result`, invokes one widening-even intrinsic, then immediately checks the result with `ASSERTEQ_64(__LINE__, ...)`. The cases are grouped by intrinsic variant: byte->halfword first, then halfword->word, word->doubleword, and finally quadword-form widening. There is no looping or branching beyond whatever `ASSERTEQ_64` does on failure.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU directive: `/* { dg-options "-mlsx -w -fno-strict-aliasing" } */`

## Integration Points
This test plugs into the GCC testsuite's LoongArch LSX bucket. It depends on compiler support for LSX intrinsic headers, instruction selection for widening-even adds, and the testsuite harness's runtime comparison helpers.

## Risks
- The file relies on type-punning through `unsigned long *` into vector storage; the explicit `-fno-strict-aliasing` flag is part of the test contract.
- Coverage is value-driven rather than exhaustive. It stresses zeros, all-ones, sign-looking patterns, and carry-heavy cases, but not every lane permutation.
- Unused scalar locals are boilerplate from the generator and can obscure the minimal real signal.

## Test/Build Signals
- Must compile with `-mlsx`.
- Expected success signal is silent completion of `main`.
- Any mismatch should be reported at the failing `__LINE__` through `ASSERTEQ_64`, making runtime execution, not just compilation, the real validation signal.
