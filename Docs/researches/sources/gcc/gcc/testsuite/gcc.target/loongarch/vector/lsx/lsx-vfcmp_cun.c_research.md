# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_cun.c

## Purpose
This file validates the LSX unordered-compare predicate. It checks that the compare reports true exactly for operand pairs treated as unordered and false for ordinary ordered values.

## Important APIs/data structures
- `__lsx_vfcmp_cun_s` and `__lsx_vfcmp_cun_d` are the focal intrinsics.
- `__m128`, `__m128d`, and `__m128i` provide float, double, and mask storage.
- `ASSERTEQ_64` checks the compare result against the expected boolean mask vector.

## Control flow
`main` is a list of explicit test vectors. Each block writes integer bit patterns into float or double lanes, fills `__m128i_result` with the expected mask, calls the unordered compare intrinsic, and asserts. The source covers both element widths and alternates between clearly ordered values and intentionally suspicious encodings to force unordered results.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu compile flags `-mlsx -w -fno-strict-aliasing`

## Integration points
The file integrates as a standalone runtime test in GCC's LoongArch LSX suite. It provides predicate-specific signal for backend code generation, helping separate unordered compare regressions from other vector compare failures.

## Risks
- Raw stores into vector lanes make the test concise but opaque.
- Because unordered behavior is tied to special IEEE encodings, interpretation errors in the case list are possible.
- There is no loop or helper abstraction, so duplicated setup code increases maintenance friction.

## Test/build signals
- Passing means the backend produced correct masks for unordered comparisons on both single and double lanes.
- A failure usually points to NaN/unordered classification or to incorrect compare opcode selection.
- The test also implicitly checks lane mask packing because expected values are asserted at 64-bit granularity.
