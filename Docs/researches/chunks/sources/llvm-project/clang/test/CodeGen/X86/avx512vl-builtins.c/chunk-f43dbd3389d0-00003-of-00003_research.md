## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins.c`

Partial chunk of a Clang CodeGen test for AVX-512VL x86 intrinsic lowering. The visible code defines small wrapper functions around AVX-512VL intrinsics and uses `// CHECK:` comments for FileCheck expectations against generated LLVM IR.

Purpose: verify that Clang lowers selected masked AVX-512VL builtins to the expected LLVM IR operations, including `shufflevector`, `select`, `icmp`, `and`, `fpext`, and AVX-512 conversion intrinsics.

Important symbols and tested intrinsic families:
- Masked move/duplicate/shuffle:
  - `_mm256_mask_moveldup_ps`, `_mm256_maskz_moveldup_ps`
  - `_mm_mask_shuffle_epi32`, `_mm_maskz_shuffle_epi32`
  - `_mm256_mask_shuffle_epi32`, `_mm256_maskz_shuffle_epi32`
  - `_mm256_permutex2var_epi32`, `_mm256_mask_permutex2var_epi32`
- Masked vector moves:
  - `_mm_mask_mov_pd`, `_mm_maskz_mov_pd`
  - `_mm256_mask_mov_pd`, `_mm256_maskz_mov_pd`
  - `_mm_mask_mov_ps`, `_mm_maskz_mov_ps`
  - `_mm256_mask_mov_ps`, `_mm256_maskz_mov_ps`
- Half/float conversions:
  - `_mm_mask_cvtph_ps`, `_mm_maskz_cvtph_ps`
  - `_mm256_mask_cvtph_ps`, `_mm256_maskz_cvtph_ps`
  - `_mm_mask_cvtps_ph`, `_mm_maskz_cvtps_ph`
  - `_mm256_mask_cvtps_ph`, `_mm256_maskz_cvtps_ph`
  - rounded variants using `_MM_FROUND_TO_ZERO` and `_MM_FROUND_NO_EXC`
- Integer comparison mask intrinsics:
  - `_mm_cmpeq_epi32_mask`, `_mm_cmpeq_epi64_mask`
  - `_mm_cmpgt_epi32_mask`, `_mm_cmpgt_epi64_mask`
  - 256-bit and masked variants.

Configuration and test mechanics:
- `CHECK-LABEL` anchors each wrapper function.
- `CHECK` lines assert IR-level lowering patterns rather than final assembly.
- `TEST_CONSTEXPR(...)` checks compile-time constant evaluation behavior for several intrinsics.
- Helper match macros such as `match_m256`, `match_v4si`, `match_v8si`, `match_m128d`, `match_m256d`, and `match_m128` are referenced but not defined in this chunk.

Dependencies:
- Requires Clang’s x86 intrinsic headers and vector typedefs such as `__m128`, `__m256`, `__m128i`, `__m256i`, `__m128d`, `__m256d`, `__mmask8`, `__v4si`, `__v8si`, and `__v8sf`.
- Depends on LLVM FileCheck conventions.
- Depends on target features for AVX-512VL-related intrinsic availability, though the run lines and feature flags are outside this chunk.

Integration role:
- This file is part of Clang’s regression suite for x86 builtin CodeGen.
- It protects frontend intrinsic definitions and lowering from regressions, especially mask semantics:
  - masked forms select between computed result and passthrough operand;
  - maskz forms select between computed result and zero;
  - comparison mask forms lower to vector `icmp`, optionally combined with an input mask via `and`.

Risks and fragile areas:
- `CHECK` expectations are tightly coupled to LLVM IR shape. Legitimate optimization or canonicalization changes can break the test even if semantics remain correct.
- Shuffle masks are especially error-prone because lane-local behavior differs between 128-bit and 256-bit forms.
- Mask width must match the vector lane count; incorrect truncation or extension could silently affect semantics.
- Conversion tests rely on specific intrinsic names such as `@llvm.x86.avx512.mask.vcvtps2ph.128` and `.256`, making them sensitive to intrinsic renaming or lowering refactors.
- The constexpr checks help catch semantic errors in header-level constant evaluation, not just IR emission.

Study notes:
- For masked intrinsics, read each test as “compute vector result, then apply lane mask with `select`.”
- For `_mask_*`, inactive lanes come from passthrough `__W`.
- For `_maskz_*`, inactive lanes become zero.
- For compare-mask intrinsics, unmasked comparisons produce vector predicate masks; masked forms additionally `and` the predicate with the supplied mask.
- The visible chunk is only a partial view, so file-level run commands, includes, target attributes, and helper macro definitions are not available here.
