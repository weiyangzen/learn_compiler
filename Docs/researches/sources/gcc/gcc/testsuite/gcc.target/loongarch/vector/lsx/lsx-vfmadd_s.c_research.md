# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfmadd_s.c

## Purpose
This file validates LSX single-precision fused arithmetic for two operations grouped under one source: `__lsx_vfmadd_s` and `__lsx_vfmsub_s`. It checks four-lane fused multiply-add/subtract behavior across zeros, infinities, NaNs, mixed integer-like payloads, and sign-sensitive corner cases.

## Important APIs/Data Structures
- `__lsx_vfmadd_s(__m128, __m128, __m128)`: fused multiply-add on four float lanes.
- `__lsx_vfmsub_s(__m128, __m128, __m128)`: fused multiply-subtract on four float lanes.
- `__m128`: vector storage for operands and expected results.
- `ASSERTEQ_32(__LINE__, expected, actual)`: bitwise four-lane validation.
- Raw `int *` lane stores encode exact float payloads.

## Control Flow
- The file starts with a long sequence of `vfmadd_s` cases.
- The second half transitions to `vfmsub_s` cases with the same case structure.
- Every case follows the same pattern: populate three operands, populate expected output, call intrinsic, assert.
- There are no loops or abstraction layers; each regression is explicit and self-contained.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC target testsuite handling of `dg-options`.

## Integration Points
- Exercises LSX float fused arithmetic in the LoongArch GCC backend.
- Because the expected results are bitwise, the test covers backend decisions around NaN propagation and signed-zero handling, not just approximate arithmetic.
- The file acts as a grouped regression container for both add and subtract fused forms.

## Risks
- The grouped scope is easy to miss from the filename.
- Several cases use unusual encodings that read more like backend bug reproductions than human-designed numeric examples, which helps regression coverage but hurts readability.
- Exact payload matching can make legitimate implementation-policy changes look like regressions.
- The generic variable scaffold leaves many unused locals in the function body.

## Test/Build Signals
- Built with `-mlsx -w -fno-strict-aliasing`.
- `ASSERTEQ_32` makes each case line-addressable when it fails.
- Passing indicates GCC accepts and lowers both float fused intrinsics consistently with the expected LSX semantics captured here.
