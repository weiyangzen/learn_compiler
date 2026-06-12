# Research: sources/gcc/gcc/config/i386/avx512vldqintrin.h

## Purpose

This header exposes GCC's AVX-512VL+AVX-512DQ intrinsic layer for 128-bit and 256-bit operations that center on 64-bit integer lanes and selected floating-point helper instructions. Its role is to present Intel-style intrinsic names while forwarding almost everything directly to GCC x86 builtins, with a small amount of target gating and optimized-vs-macro wrapper selection.

## Important APIs/Data Structures

- Feature gating:
  - Requires inclusion through `<immintrin.h>`.
  - Enables `avx512vl,avx512dq` locally with `#pragma GCC target(...)` when needed.
- Core API families:
  - FP-to-int64 conversions:
    - `_mm256_cvttpd_epi64`, `_mm_cvttps_epi64`, `_mm256_cvtpd_epu64`, `_mm_cvtps_epu64`
    - masked and maskz variants for each conversion family
  - Int64-to-FP conversions:
    - `_mm256_cvtepi64_pd`, `_mm_cvtepu64_ps`, `_mm256_cvtepi64_ps`
  - 64-bit multiplication:
    - `_mm_mullo_epi64`, `_mm256_mullo_epi64`, plus masked variants
  - Broadcast helpers from narrow vectors:
    - `_mm256_broadcast_f64x2`, `_mm256_broadcast_i64x2`
    - `_mm256_broadcast_f32x2`, `_mm256_broadcast_i32x2`
    - 128-bit `_mm_broadcast_i32x2`
  - Bitwise floating helpers:
    - `_mm256_mask_and_pd`, `_mm_mask_or_ps`, `_mm256_maskz_xor_pd`, `_mm_mask_andnot_ps`
  - Mask/vector conversion helpers:
    - `_mm_movm_epi32`, `_mm256_movm_epi64`
    - `_mm_movepi32_mask`, `_mm256_movepi64_mask`
  - Extract/insert helpers for 64-bit lane groups:
    - `_mm256_extractf64x2_pd`, `_mm256_extracti64x2_epi64`
    - `_mm256_insertf64x2`, `_mm256_inserti64x2`
    - masked and maskz variants
  - Range/reduce helpers:
    - `_mm256_reduce_pd`, `_mm_reduce_ps`
    - `_mm256_range_pd`, `_mm_mask_range_ps`
  - Floating-point classification:
    - `_mm256_fpclass_pd_mask`, `_mm_mask_fpclass_ps_mask`

## Control Flow

The header's logic is mostly declarative:

1. It enforces inclusion via `<immintrin.h>` and establishes AVX-512VL/DQ target state if the translation unit does not already have it.
2. It emits a long sequence of inline wrappers. Each wrapper:
   - converts public intrinsic types to GCC vector types,
   - forwards to a specific `__builtin_ia32_*` builtin,
   - supplies either a pass-through destination, a zero vector, or an undefined vector as the merge operand,
   - applies a full mask (`-1`) for unmasked forms or forwards `__mmask8` for masked forms.
3. Under `__OPTIMIZE__`, immediate-based helpers such as extract/insert/range/reduce/fpclass are emitted as inline functions. Otherwise the file falls back to macros that invoke the same builtins directly.
4. If the header enabled the ISA locally, it restores the previous compiler target state at the end.

Unlike `avx512vlbwintrin.h`, this file contains very little synthesized algorithmic logic. Most operations are one-step wrappers, and even the higher-level range/reduce helpers simply expose single backend builtins.

## Dependencies

- Direct include contract: `<immintrin.h>`.
- ISA requirements: AVX-512VL and AVX-512DQ.
- Shared intrinsic types from the surrounding x86 intrinsic stack:
  - `__m128`, `__m256`, `__m128d`, `__m256d`, `__m128i`, `__m256i`
  - `__mmask8`
- Cross-header helper intrinsics:
  - `_mm_avx512_setzero_pd`, `_mm_avx512_setzero_ps`, `_mm_avx512_setzero_si128`
  - `_mm256_avx512_setzero_pd`, `_mm256_avx512_setzero_ps`, `_mm256_avx512_setzero_si256`
  - `_mm256_avx512_undefined_pd`, `_mm256_avx512_undefined_ps`, `_mm256_avx512_undefined_si256`
  - `_mm_avx512_undefined_si128`
- Backend dependency:
  - GCC x86 builtins such as `__builtin_ia32_cvttpd2qq256_mask`, `__builtin_ia32_broadcasti64x2_256_mask`, `__builtin_ia32_reduceps256_mask`, `__builtin_ia32_fpclasspd128_mask`, and related families.

## Integration Points

- This file is a leaf in the user-facing intrinsic include chain: code includes `<immintrin.h>`, then reaches these AVX-512VL/DQ wrappers transitively.
- It integrates tightly with adjacent AVX-512 support headers because its wrappers depend on shared zero/undefined constructors rather than defining their own storage helpers.
- The mask conversion helpers bridge AVX-512 mask registers and ordinary SIMD integer vectors, which makes this file an integration boundary between predicate-style and vector-style code.
- The range/reduce/fpclass families integrate directly with compiler builtin support for newer AVX-512DQ semantics; the header itself does not emulate those instructions.

## Risks

- Many APIs take immediates (`__imm`, mode selectors for range/reduce/fpclass). When callers violate constant-expression expectations, failures will emerge from builtin expansion rather than from richer wrapper-level checking.
- The semantics of conversion intrinsics are delegated entirely to backend builtins, including truncation vs rounded conversion and signed vs unsigned behavior. Any backend mismatch would surface directly here because the header adds no correction layer.
- Several unmasked broadcasts and inserts use undefined or zero merge operands depending on the instruction family. That is correct for intrinsic lowering, but it means maintenance mistakes in the chosen merge operand would alter architectural semantics.
- `__OPTIMIZE__` splits the implementation style between inline functions and macros, which can change debugging ergonomics and diagnostics across build modes.
- Because nearly every function is a thin wrapper, regressions are likely to be broad if a builtin signature, mask convention, or cross-header helper name changes.

## Test/Build Signals

- The file contains no self-tests and no standalone build logic.
- Observable build-time signals are:
  - direct-include hard error unless it is reached through `<immintrin.h>`,
  - target push/pop around local AVX-512VL/DQ enablement,
  - pervasive `__always_inline__` wrappers,
  - `__OPTIMIZE__` split between inline wrappers and macro fallbacks for immediate-heavy helpers.
- Practical validation for this header is compile/codegen based:
  - successful type checking of intrinsic signatures,
  - correct lowering of signed/unsigned 64-bit conversion families,
  - correct handling of merge, zeroing, and mask propagation,
  - correct backend support for range/reduce/fpclass and extract/insert instructions.
