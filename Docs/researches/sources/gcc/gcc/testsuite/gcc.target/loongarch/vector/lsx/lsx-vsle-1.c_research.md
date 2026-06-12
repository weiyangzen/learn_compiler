# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsle-1.c

## Purpose
This file is a runtime correctness test for signed LSX vector less-than-or-equal compares. It verifies `__lsx_vsle_b`, `__lsx_vsle_h`, `__lsx_vsle_w`, and `__lsx_vsle_d` over a range of signed-looking lane patterns.

## Important APIs/data structures
- `__m128i`: the active vector type for operands, outputs, and expected masks.
- `__lsx_vsle_b`, `__lsx_vsle_h`, `__lsx_vsle_w`, `__lsx_vsle_d`: signed compare intrinsics under test.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness comparison macro returning the test verdict for each case.
- Expected results are encoded as mask vectors with per-lane all-ones or zeros, which is the key output structure.

## Control flow
`main` executes as a flat sequence of signed-compare checks:
1. Populate `op0`, `op1`, and expected mask.
2. Call the chosen `vsle_*` intrinsic.
3. Assert equality.

The test cases intentionally vary equality, strict less-than, greater-than, and mixed-lane scenarios to ensure signed comparison semantics hold at each element width.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- `-mlsx -w -fno-strict-aliasing` from the DejaGnu directive.

## Integration points
- Covers the signed branch of the LSX compare family and pairs naturally with the unsigned companion file `lsx-vsle-2.c`.
- Exercises compiler support for compare-mask generation at multiple lane widths.
- Integrates into the shared GCC LoongArch runtime regression path.

## Risks
- Signedness bugs can hide if the sampled values do not fully stress extremes like minimum signed lane values; this file is broad but still example-driven.
- Manual mask construction can be difficult to audit, especially with mixed lane widths encoded into 64-bit chunks.
- The aliasing-sensitive initialization approach depends on the specified flags.

## Test/build signals
- Runtime test compiled with `-mlsx -w -fno-strict-aliasing`.
- Contains 30 `ASSERTEQ_64` checks.
- Focuses on signed `vsle_*` forms only.
- Passing means every lane-wise signed less-than-or-equal compare matched the expected mask and `main` returned `0`.
