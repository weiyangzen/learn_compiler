# Research: sources/gcc/gcc/config/rs6000/smmintrin.h

**Purpose**

`smmintrin.h` is a partial SSE4 compatibility header for PowerPC. It exists to help x86 intrinsic-heavy code compile on `powerpc64le` by mapping a subset of Intel SSE4 intrinsics onto Altivec/VSX operations and PowerPC floating-point-status builtins. The header explicitly warns that the implementation is incomplete and that semantic review is the caller's responsibility.

**Important APIs/Data Structures**

- Rounding-mode constants `_MM_FROUND_*` define the mode bits consumed by the round/ceil/floor helpers.
- `_mm_round_pd`, `_mm_round_sd`, `_mm_round_ps`, and `_mm_round_ss` are the core floating-point adapters. `_mm_ceil_*` and `_mm_floor_*` are macro aliases layered on top of them.
- Element insertion and extraction helpers include `_mm_insert_epi8`, `_mm_insert_epi32`, `_mm_insert_epi64`, `_mm_extract_epi8`, `_mm_extract_epi32`, `_mm_extract_epi64`, and `_mm_extract_ps`.
- Blend and mask APIs include `_mm_blend_epi16`, `_mm_blendv_epi8`, `_mm_blend_ps`, `_mm_blendv_ps`, `_mm_blend_pd`, and `_mm_blendv_pd`.
- Logical-test intrinsics `_mm_testz_si128`, `_mm_testc_si128`, `_mm_testnzc_si128`, `_mm_test_all_zeros`, `_mm_test_all_ones`, and `_mm_test_mix_ones_zeros` provide the SSE4-style bit tests, with an explicit note that x86 flags are not reproduced.
- Integer/vector data helpers cover min/max, multiply, sign and zero extension, `_mm_minpos_epu16`, `_mm_packus_epi32`, `_mm_cmpeq_epi64`, and `_mm_cmpgt_epi64`.
- The file depends on `__m128`, `__m128d`, and `__m128i` plus related vector aliases supplied by `<tmmintrin.h>` and Altivec types from `<altivec.h>`.

**Control Flow**

- The rounding intrinsics contain the most important control flow. When `_MM_FROUND_NO_EXC` is set, they save FPSCR exception-enable bits, temporarily disable exceptions, perform the vector rounding operation, and restore the saved state.
- Those same round helpers branch on the requested rounding code and switch between `vec_rint`, `vec_floor`, `vec_ceil`, and `vec_trunc`. They also insert empty inline-assembly barriers to prevent GCC from moving reads or writes across FPSCR manipulation.
- Architecture guards (`_ARCH_PWR8`, `_ARCH_PWR9`, `_ARCH_PWR10`) select different implementations or decide whether an intrinsic is exposed at all.
- Endianness guards (`__LITTLE_ENDIAN__`/`__BIG_ENDIAN__`) change how zero-extension helpers build widened vectors, because the merge direction determines which logical lanes receive zeros.
- `_mm_minpos_epu16` is one of the few explicitly iterative routines: it scans eight 16-bit lanes in a loop to compute the minimum value and its index.

**Dependencies**

- Includes `<altivec.h>` and `<tmmintrin.h>`.
- Uses PowerPC-specific builtins such as `__builtin_mffs`, `__builtin_mffsl`, `__builtin_mtfsf`, and `__builtin_set_fpscr_rn`.
- Relies on Altivec/VSX primitives such as `vec_rint`, `vec_floor`, `vec_ceil`, `vec_perm`, `vec_sel`, `vec_unpackh`, `vec_mergeh`, `vec_min`, `vec_max`, `vec_mul`, and comparison intrinsics.

**Integration Points**

- Intended as a source-portability aid for x86 code that explicitly includes Intel intrinsic headers but is being compiled for PowerPC.
- Sits on top of the existing PowerPC intrinsic stack: `tmmintrin.h` provides earlier SSSE3-style compatibility types/helpers, while this header adds the SSE4 subset implemented here.
- The architecture and endianness guards mean integration quality depends strongly on the exact Power generation and byte order selected by the build.

**Risks**

- The header states that it is not a complete SSE4 implementation, so missing APIs and semantic gaps are expected.
- Some behaviors are only approximated. The `_mm_test*` family returns boolean results but does not set x86 carry/zero flags, which can matter for code that assumes exact Intel side effects.
- Rounding helpers manipulate FPSCR state and rely on inline-assembly barriers as workarounds for scheduling issues called out in comments; changes in compiler behavior could reintroduce subtle correctness bugs.
- Availability is uneven across `_ARCH_PWR8`, `_ARCH_PWR9`, and `_ARCH_PWR10`, so code may compile on one Power target and fail or change implementation strategy on another.

**Test/Build Signals**

- The best build signal is compiling known SSE4-using code on PowerPC with this header included and confirming the expected subset of intrinsics is available for the selected `_ARCH_PWR*` level.
- Useful semantic tests would compare rounding behavior, lane insertion/extraction, blend masks, and widening conversions against x86 reference results, especially across both endiannesses.
- Because the file is header-only, regressions are likely to show up as compile errors on unsupported intrinsics, incorrect runtime vector results, or floating-point exception-state mismatches rather than linker failures.
