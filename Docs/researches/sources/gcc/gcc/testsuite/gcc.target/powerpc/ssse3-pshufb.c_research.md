# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ssse3-pshufb.c

## Purpose
Acts as a ssse3 compatibility test for `ssse3-pshufb.c`, with the source comment emphasizing: Test the 64-bit form.

## Important APIs/Data Structures
Key builtins/intrinsics: `_mm_shuffle_pi8`, `_mm_empty`, `_mm_shuffle_epi8`. Defined entry points/helpers: `ssse3_test_pshufb`, `ssse3_test_pshufb128`, `compute_correct_result_64`, `compute_correct_result_128`, `TEST`. Important macros/templates: `CHECK_H`, `TEST`. Notable file-scope data: `select = i2[i];` `r[i] = 0;` `r[i] = i1[select & 0x7];` `select = i2[i];` Headers directly named by the file: `ssse3-vals.h`, `tmmintrin.h`.

## Control Flow
Control flows through the `TEST` harness entry, which iterates over prepared vectors, computes an expected result in scalar code, then compares intrinsic output against that reference.

## Dependencies
Source-level dependencies come from `ssse3-vals.h`, `tmmintrin.h`. DejaGnu directives constrain execution/compilation via `dg-do run `; `dg-options "-O3 -mvsx -Wno-psabi" `; `dg-require-effective-target p8vector_hw `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate. Runtime variants integrate with the DejaGnu executor through `abort()`, turning any semantic mismatch into a test failure.

## Risks
The test assumes specific vector alignment, so backend or harness changes that alter alignment-sensitive lowering could cause false negatives or expose latent bugs. Conditional coverage around `__AVX__` means the 64-bit MMX-style subtest is skipped in some configurations, leaving part of the file intentionally configuration-dependent.

## Test/Build Signals
Harness mode/target gating: `dg-do run `; `dg-require-effective-target p8vector_hw `. Key build flags come from `dg-options "-O3 -mvsx -Wno-psabi" `. Success at runtime means the process returns normally without hitting `abort()`.
