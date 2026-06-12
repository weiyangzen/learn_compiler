# Research: sources/gcc/gcc/config/i386/avx512cdintrin.h

## Purpose
This header provides GCC wrappers for the AVX-512CD subset, primarily conflict-detection, leading-zero count, and mask-to-vector broadcast intrinsics. Its role is narrow compared with the larger AVX-512 headers: it maps a small set of Intel-named intrinsics onto GCC builtins and ensures the necessary target feature is enabled for the wrapper bodies.

## Important APIs/Data Structures
- Internal vector typedefs `__v8di` and `__v16si` provide the concrete operand types for 64-bit and 32-bit lane operations.
- The header reintroduces `__m512i` and `__m512d` with `__may_alias__`, reflecting Intel intrinsic API flexibility around type punning and aliasing.
- Local mask typedefs `__mmask8` and `__mmask16` appear here and are used to model lane predicates for 8-lane 64-bit and 16-lane 32-bit operations.
- Conflict-detection APIs:
  - `_mm512_conflict_epi32`
  - `_mm512_mask_conflict_epi32`
  - `_mm512_maskz_conflict_epi32`
  - `_mm512_conflict_epi64`
  - `_mm512_mask_conflict_epi64`
  - `_mm512_maskz_conflict_epi64`
- Leading-zero count APIs:
  - `_mm512_lzcnt_epi32`
  - `_mm512_mask_lzcnt_epi32`
  - `_mm512_maskz_lzcnt_epi32`
  - `_mm512_lzcnt_epi64`
  - `_mm512_mask_lzcnt_epi64`
  - `_mm512_maskz_lzcnt_epi64`
- Broadcast-from-mask APIs:
  - `_mm512_broadcastmb_epi64`
  - `_mm512_broadcastmw_epi32`

## Control Flow
- The header first rejects direct inclusion and requires entry through `<immintrin.h>`.
- If `__AVX512CD__` is absent, it pushes target options, enables `avx512cd` for the scope of the header, and records that temporary state with `__DISABLE_AVX512CD__`.
- Every intrinsic is an `extern __inline` wrapper that performs minimal control logic: cast the public vector type to the internal vector alias, select a merge operand, and invoke the corresponding builtin.
- Unmasked forms use `_mm512_setzero_si512()` as the passthrough operand together with an all-ones mask, which makes them degenerate into fully active operations.
- Masked merge forms pass the user-supplied merge vector and predicate; mask-zero forms still pass `_mm512_setzero_si512()` but use the caller's predicate.
- The header concludes by popping the temporary target state if it enabled it locally.

## Dependencies
- Depends on prior declarations from `<immintrin.h>`, especially `_mm512_setzero_si512()` and the surrounding AVX-512 type system.
- Depends entirely on GCC-provided builtins such as `__builtin_ia32_vpconflictsi_512_mask`, `__builtin_ia32_vplzcntq_512_mask`, and the broadcast builtins.
- Uses GCC vector extensions, `__may_alias__`, inline attributes, and target pragmas; this is GCC-specific infrastructure rather than a portable abstraction.

## Integration Points
- Integrates as the conflict-detection feature slice within GCC's x86 intrinsic headers; it complements broader AVX-512 foundational headers rather than replacing them.
- Bridges user code to backend instruction selection by presenting stable Intel intrinsic spellings while forcing operations through exact builtin entry points.
- Broadcast intrinsics connect mask-register state to ordinary vector-register state, which makes this header a point where AVX-512 predicate semantics and vector semantics meet.

## Risks
- Because the file locally typedefs public-facing vector and mask types, it depends on those definitions remaining layout-compatible with the rest of the intrinsic stack.
- The header is small but semantically specialized: conflict-detection and lzcnt operations are easy to miswire if a 32-bit and 64-bit builtin or mask width is swapped.
- The aliasing-permissive `__m512i` and `__m512d` definitions are intentional for the intrinsic API, but they increase sensitivity to compiler assumptions if the surrounding type model changes.
- As with other intrinsic headers that auto-enable ISA support through pragmas, compilation can succeed even when the enclosing file was not globally compiled with `-mavx512cd`, which can hide target-feature provenance.

## Test/Build Signals
- The only explicit build-time failure path in-file is the direct-inclusion `#error`.
- Compilation success depends on GCC understanding the `avx512cd` target pragma and all referenced `__builtin_ia32_*` hooks.
- There are no alternate macro fallback paths or embedded tests; the absence of `__OPTIMIZE__` splits suggests a comparatively simple wrapper layer.
- The push/pop pragma symmetry is a signal that this header is intended to be safely included in translation units that may or may not already target AVX-512CD.
