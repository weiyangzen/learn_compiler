# Research: sources/gcc/gcc/config/i386/avx512fp16vlintrin.h

## Purpose
This header exposes GCC's AVX-512 FP16 plus AVX-512VL intrinsic surface for 128-bit and 256-bit vectors. It is the VL companion to the wider FP16 support and wraps GCC builtins with Intel-style intrinsic names, plus a few helper casts, set/bitwise helpers, and complex-half convenience aliases.

## Important APIs and Data Structures
- Core vector types are `__m128h`, `__m256h`, `__m128i`, `__m256i`, `__m128`, `__m256`, `__m128d`, `__m256d`, and mask types `__mmask8` and `__mmask16`.
- Early helpers provide casts between half, integer, single, and double vector types, lane extraction/extension between `__m128h` and `__m256h`, and small helpers such as `_mm_avx512_set1_ps`, `_mm256_avx512_set1_ps`, and AVX-512-specific bitwise helpers.
- Arithmetic families cover half-precision add/sub/mul/div, min/max, compare, sqrt/rsqrt/rcp, scale, reduce, roundscale, fpclass, exponent extraction, and mantissa normalization for 128-bit and 256-bit vectors, usually in plain, masked, and mask-zero forms.
- Conversion families dominate the middle of the file: FP16 to and from signed and unsigned 16/32/64-bit integer vectors, FP16 to and from `ps`/`pd`, truncating variants, and scalar `_Float16` helpers.
- The tail adds fused multiply-add/subtract permutations for half vectors and complex-half helpers such as conjugation, fused complex multiply/add, and compatibility macros mapping `_mm_mul_pch` and `_mm_cmul_pch` onto newer `f*` intrinsic spellings.

## Control Flow
- The header hard-requires inclusion through `<immintrin.h>` and then conditionally enables `avx512fp16,avx512vl` via `#pragma GCC target` when the translation unit was not already compiled with both features.
- Most operations are inline wrappers that immediately cast arguments to GCC vector builtin types such as `__v8hf`, `__v16hf`, `__v4sf`, `__v8di`, or call `__builtin_ia32_*` entry points.
- Some APIs are macros rather than inline functions when GCC needs direct builtin expansion for immediate operands or classifier constants, including compare, reduce, roundscale, fpclass, and getmant forms.
- Masked forms consistently thread passthrough vectors or explicit zero vectors into builtin mask operands, so the file's main logic is argument reshaping rather than algorithmic control flow.

## Dependencies
- Depends on `<immintrin.h>` for surrounding type definitions, baseline helper intrinsics, and inclusion order.
- Depends on GCC target macros `__AVX512FP16__` and `__AVX512VL__`, and on GCC support for many `__builtin_ia32_*` FP16/vector builtins.
- Uses helper intrinsics defined elsewhere in the x86 intrinsic stack, such as `_mm256_avx512_setzero_ps`, `_mm256_avx512_insertf128_ps`, `_mm512`-style undefined/zero helpers, and integer xor/set helpers for complex-half sign manipulation.

## Integration Points
- This file is consumed indirectly through `<immintrin.h>` by user code expecting Intel-compatible AVX-512 FP16 VL intrinsics.
- It integrates with GCC's backend through builtin names that lower to AVX-512 FP16/VL machine instructions; the header itself is only a frontend contract layer.
- The complex-half aliases at the end preserve compatibility with older or alternate intrinsic names, which matters for code shared with Intel intrinsic ecosystems.

## Risks
- The file is very large and thinly wrapped, so any backend builtin signature change or mask-type mismatch would break many APIs at once.
- Macro-based APIs provide less type checking and can evaluate immediate arguments in ways that differ from inline functions; they also rely on callers supplying valid constant control fields.
- The cast-heavy style assumes ABI-stable vector type layouts across helper types. That is normal for GCC intrinsics, but it means mistakes in helper definitions propagate silently.
- The conditional `#pragma GCC target` path changes per-function codegen inside a translation unit, so build systems that expect uniform target flags can be surprised.

## Test/Build Signals
- A direct include produces a compile-time error: users must include `<immintrin.h>`.
- Availability is gated by `__AVX512FP16__` and `__AVX512VL__`; otherwise the header pushes a temporary target option block and pops it at the end.
- `__OPTIMIZE__` is not the main split here, so most APIs stay as inline functions in both optimized and non-optimized builds.
- The strongest validation signal is successful compilation of masked, conversion, and FMA-family call sites against GCC's builtin set; runtime behavior is almost entirely delegated to backend instruction lowering.
