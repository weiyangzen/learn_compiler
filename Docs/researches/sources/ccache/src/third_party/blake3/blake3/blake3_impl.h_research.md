# Research: sources/ccache/src/third_party/blake3/blake3/blake3_impl.h

## Purpose
`blake3_impl.h` is the internal contract for this BLAKE3 subtree. It centralizes platform detection, common constants, helper routines for little-endian word conversion and counters, internal flag definitions, SIMD-width configuration, and declarations for all backend-specific entry points. Every implementation file in this work item depends on it.

## Important APIs/data structures
- `enum blake3_flags`: internal per-block/per-node flags such as `CHUNK_START`, `CHUNK_END`, `PARENT`, `ROOT`, `KEYED_HASH`, `DERIVE_KEY_CONTEXT`, and `DERIVE_KEY_MATERIAL`.
- Platform/ABI macros:
  - `INLINE`, `NOEXCEPT`
  - `IS_X86`, `IS_X86_64`, `IS_X86_32`, `IS_AARCH64`
  - `BLAKE3_USE_NEON`
  - `MAX_SIMD_DEGREE`, `MAX_SIMD_DEGREE_OR_2`
- Shared constants:
  - `IV[8]`: initialization vector words.
  - `MSG_SCHEDULE[7][16]`: per-round message permutation schedule.
- Utility helpers:
  - `highest_one`, `popcnt`, `round_down_to_power_of_2`
  - `counter_low`, `counter_high`
  - `load32`, `store32`
  - `load_key_words`, `load_block_words`, `store_cv_words`
- Core API declarations:
  - Dispatch layer: `blake3_compress_in_place`, `blake3_compress_xof`, `blake3_xof_many`, `blake3_hash_many`, `blake3_simd_degree`
  - Tree-compression helpers: `blake3_compress_subtree_wide`, optional TBB join helper
  - Backend-specific implementations for portable, SSE2, SSE4.1, AVX2, AVX-512, and NEON

## Control flow
- The header does not implement the full hash pipeline, but it determines which backend code even compiles:
  - Detect x86-64, x86-32, and AArch64 from compiler predefined macros.
  - Autodetect `BLAKE3_USE_NEON` unless the build overrides it; big-endian ARM disables NEON here.
  - Derive `MAX_SIMD_DEGREE` from x86 / NEON / scalar configuration.
- The inline helpers embody dataflow assumptions used everywhere else:
  - Counters are split into low/high 32-bit lanes.
  - Block and key material are loaded little-endian word by word.
  - Compression values are serialized back into output bytes with `store_cv_words`.
- The backend declarations define the dispatch surface consumed in `blake3_dispatch.c`.

## Dependencies
- Standard headers: `assert.h`, `stdbool.h`, `stddef.h`, `stdint.h`, `string.h`.
- Public API header `blake3.h`.
- On MSVC x86, `<intrin.h>` is included for bit-scan helpers.
- Optional TBB integration is guarded by `BLAKE3_USE_TBB`.

## Integration points
- All implementation units in this work item include this header.
- The public `blake3.h` constants such as `BLAKE3_BLOCK_LEN`, `BLAKE3_OUT_LEN`, and `BLAKE3_KEY_LEN` are consumed here and propagated to backend code.
- `blake3_dispatch.c` relies on these declarations to call optimized backends.
- Assembly files must export symbols with signatures matching the declarations here.
- Higher-level tree hashing code depends on `MAX_SIMD_DEGREE`, `blake3_simd_degree()`, and the subtree helper declarations.

## Risks
- The internal API is broad; any mismatch between declarations here and the C/assembly implementations would become an ABI bug rather than a type-safe compile error when assembly is involved.
- Endianness assumptions are explicit in `load32`/`store32` and in NEON gating; porting to big-endian targets would require more than just compiler support.
- `MAX_SIMD_DEGREE` is compile-time and optimistic for x86 (`16`), while actual runtime degree may be smaller; callers must use `blake3_simd_degree()` when they need the dynamic value.
- `highest_one` assumes nonzero input; callers rely on `round_down_to_power_of_2(x | 1)` style normalization to avoid undefined cases.

## Test/build signals
- The header encodes the supported compiler matrix directly: GCC, Clang, and MSVC are called out in comments and macro branches.
- `BLAKE3_USE_NEON` can be forced by the build, which is a practical testing hook for ARM-specific code paths.
- `BLAKE3_USE_TBB` and `BLAKE3_NO_*` families indicate this subtree is expected to build in multiple feature configurations.
- The big-endian AArch64 path is intentionally disabled, which is a strong signal that CI or local coverage for that target is absent or insufficient.
