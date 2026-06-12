# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-dest-false-dep-for-glc.c

## Purpose
Compile-only regression test for `dest-false-dep-for-glc` that ensures GCC accepts and lowers the source pattern without a past code-generation or middle-end failure.

## Important APIs/Data Structures
Defined functions: foo0, foo1, foo2, foo3. Key intrinsics or builtin entry points: _mm256_permutevar8x32_epi32, _mm256_permute4x64_epi64, _mm256_permute4x64_pd, _mm256_permutevar8x32_ps. File-scope data used by the test: __m256i, __m256d, __m256.

## Control Flow
The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch.

## Dependencies
Headers or reused sources: immintrin.h. Target/build options are driven by DejaGNU directives such as `dg-options "-mavx2 -mtune=generic -mtune-ctrl=dest_false_dep_for_glc -O2" `.

## Integration Points
The source also integrates directly with the x86 intrinsic interface through calls such as _mm256_permutevar8x32_epi32, _mm256_permute4x64_epi64, _mm256_permute4x64_pd, _mm256_permutevar8x32_ps. DejaGNU `dg-final` scans are part of the integration contract here: the file is not only compiled or run, it is also matched against expected assembler or tree-dump signatures.

## Risks
The test is sensitive to backend spelling and optimization details, so harmless instruction selection changes or dump-format churn can break it even when semantics stay correct.

## Test/Build Signals
- `dg-do compile `
- `dg-options "-mavx2 -mtune=generic -mtune-ctrl=dest_false_dep_for_glc -O2" `
