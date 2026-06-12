# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vseqi.c

## Purpose
This file is a runtime correctness test for LSX vector-equality-against-immediate intrinsics. It checks that `__lsx_vseqi_b`, `__lsx_vseqi_h`, `__lsx_vseqi_w`, and `__lsx_vseqi_d` compare each lane against signed immediates and return the expected all-ones or zero lane masks.

## Important APIs/data structures
- `__m128i`: the active vector type used for all comparisons.
- `__lsx_vseqi_b`, `__lsx_vseqi_h`, `__lsx_vseqi_w`, `__lsx_vseqi_d`: immediate-form equality intrinsics under test.
- Signed immediate constants including positive, negative, and zero values are embedded directly at call sites, which is the main distinction from `lsx-vseq.c`.
- `ASSERTEQ_64(__LINE__, expected, actual)` from `../simd_correctness_check.h` validates the produced 128-bit mask.

## Control flow
`main` is again linear. Each block:
1. Fills one input vector and one expected-result vector.
2. Invokes a `vseqi` intrinsic with a literal immediate.
3. Compares output and expected mask with `ASSERTEQ_64`.
4. Continues to the next case.

The test matrix emphasizes immediate encoding boundaries and sign interpretation by using values such as `15`, `0`, `-1`, `-14`, and other small signed constants across byte, halfword, word, and doubleword comparisons.

## Dependencies
- `../simd_correctness_check.h` for runtime assertions.
- `<lsxintrin.h>` for LSX types and intrinsic prototypes.
- GCC testsuite options `-mlsx -w -fno-strict-aliasing`.

## Integration points
- This file validates the compiler’s intrinsic frontend and instruction selection for immediate compare forms, which are typically encoded differently from vector-vector compares.
- It fits the standard LSX runtime harness style used across the LoongArch testsuite.
- Failures would usually indicate wrong immediate sign extension, lane decoding, or compare lowering.

## Risks
- Immediate coverage is representative rather than exhaustive; invalid encodings or rare boundary cases outside the sampled range are not covered here.
- As with neighboring LSX tests, the vector setup relies on aliasing-sensitive stores and therefore on the supplied compile flags.
- The template keeps unused locals, which can make manual auditing noisier.

## Test/build signals
- Uses `-mlsx -w -fno-strict-aliasing`.
- Runs as a normal executable test with `main`.
- Contains 44 `ASSERTEQ_64` checks.
- A pass means every sampled immediate compare produced the expected lane mask and the process exited with `0`.
