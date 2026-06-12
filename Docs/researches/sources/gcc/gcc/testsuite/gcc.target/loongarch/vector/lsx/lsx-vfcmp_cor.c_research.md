# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_cor.c

## Purpose
This source validates the LSX ordered-compare predicate. Its job is to ensure the intrinsic returns true masks only when both floating operands are ordered values and false masks when unordered encodings are involved.

## Important APIs/data structures
- `__lsx_vfcmp_cor_s` and `__lsx_vfcmp_cor_d` are the only intrinsics under test.
- `__m128`, `__m128d`, and `__m128i` represent operand vectors and boolean mask outputs.
- `ASSERTEQ_64` performs the mask comparison.

## Control flow
The file uses a flat sequence of scalarized vector initializations and assertions. Single-precision cases appear first, then double-precision cases. Every block follows the same pattern: populate operands with exact lane encodings, define the expected all-ones/all-zeros mask, call the intrinsic, and assert immediately.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- Test compile options `-mlsx -w -fno-strict-aliasing`

## Integration points
This test sits in the LoongArch vector testsuite as a narrow semantic check for ordered comparison behavior. It integrates with GCC's runtime test harness and verifies that intrinsic expansion preserves the target instruction's ordered predicate semantics.

## Risks
- The meaning of many cases depends on recognizing special floating encodings from raw integers, which is easy to misread during maintenance.
- There is no abstraction around case generation, so adding or auditing cases is manual.
- The file isolates one predicate well, but it does not cross-check against a software reference implementation.

## Test/build signals
- Compilation confirms the ordered-compare intrinsics are accepted for LSX targets.
- Runtime success indicates that true/false mask generation matches the expected ordered predicate for both widths.
- Assertion failures likely indicate NaN classification or predicate selection errors rather than arithmetic issues.
