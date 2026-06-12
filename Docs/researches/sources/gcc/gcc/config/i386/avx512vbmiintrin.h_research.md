# Research: sources/gcc/gcc/config/i386/avx512vbmiintrin.h

## Purpose
This header provides the 512-bit AVX-512 VBMI intrinsic layer for byte-level permutation and multi-shift operations. It is smaller than the VBMI2 header and focuses on permutation-centric instructions.

## Important APIs and Data Structures
- Uses `__m512i` and `__mmask64`.
- Exposes `_mm512_multishift_epi64_epi8` and its masked variants, backed by `__builtin_ia32_vpmultishiftqb512_mask`.
- Exposes `_mm512_permutexvar_epi8` and masked forms, backed by `__builtin_ia32_permvarqi512_mask`.
- Exposes two-source permutation APIs `_mm512_permutex2var_epi8`, `_mm512_mask_permutex2var_epi8`, `_mm512_mask2_permutex2var_epi8`, and `_mm512_maskz_permutex2var_epi8`, backed by `vpermt2`/`vpermi2` builtins.

## Control Flow
- The header enforces `<immintrin.h>` inclusion and pushes `#pragma GCC target("avx512vbmi")` when needed.
- Every intrinsic is a thin inline wrapper that only rearranges argument order for the backend builtin and supplies either an all-ones mask, a merge vector, or a zero vector/undefined vector where the builtin requires one.
- There are no macro-vs-inline branches and no algorithmic decisions beyond mask selection.

## Dependencies
- Depends on GCC backend builtins for `vpmultishiftqb`, `permvarqi`, `vpermt2varqi`, and `vpermi2varqi`.
- Depends on `<immintrin.h>` for vector types and helper intrinsics such as `_mm512_setzero_si512()` and `_mm512_undefined_epi32()`.
- Requires `__AVX512VBMI__` or the ability to use a temporary target pragma.

## Integration Points
- Integrated into the SIMD frontend layer as the 512-bit VBMI permutation header.
- Relevant to text processing, table lookups, data shuffles, and packed-byte decoding code that needs arbitrary byte-index permutations.
- Serves as the base pattern for the VL companion header, which reproduces the same API classes for 128-bit and 256-bit vectors.

## Risks
- Correctness depends on operand ordering into the builtins, especially for the `permutex2var` versus `mask2_permutex2var` forms where source and index roles differ.
- The use of undefined merge values in unmasked forms is correct for builtin lowering, but it means accidental consumer inspection of inactive lanes would be undefined if masking semantics are misunderstood.
- There is no local validation of permutation indices or masks, so misuse compiles cleanly.

## Test/Build Signals
- Direct inclusion is intentionally rejected.
- Target gating via `__AVX512VBMI__` and the corresponding pragma block is the main compile-time feature signal.
- Useful build verification is compile coverage across multishift, permutexvar, permutex2var, and mask2 variants, because the wrappers themselves are trivial but argument order is easy to regress.
