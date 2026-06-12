# Research: sources/ccache/src/third_party/blake3/blake3/blake3_dispatch.c

## Purpose
`blake3_dispatch.c` is the runtime dispatch layer for the embedded BLAKE3 implementation. It decides which backend to use for compression, extendable-output generation, batched hashing, and SIMD-width reporting, based on compile-time feature masks and runtime CPU feature detection. It is the file that turns the multiple backend-specific entry points declared in `blake3_impl.h` into the public internal API used by the rest of the BLAKE3 code.

## Important APIs/data structures
- `enum cpu_feature`: bitmask for `SSE2`, `SSSE3`, `SSE41`, `AVX`, `AVX2`, `AVX512F`, `AVX512VL`, plus `UNDEFINED` as the cache sentinel.
- `g_cpu_features`: process-global cached feature mask. It is atomic when `BLAKE3_ATOMICS` is enabled, falls back to Windows interlocked ops on MSVC, and otherwise becomes a plain integer.
- `xgetbv`, `cpuid`, `cpuidex`: x86-only helpers used to query CPU and OS support for SIMD state.
- `get_cpu_features()`: lazily computes and caches the dispatch mask.
- Dispatch entry points:
  - `blake3_compress_in_place`
  - `blake3_compress_xof`
  - `blake3_xof_many`
  - `blake3_hash_many`
  - `blake3_simd_degree`

## Control flow
- The file first defines a portability layer for atomics. The intent is to avoid repeated CPUID/XGETBV probing while remaining safe across threads when the build environment supports atomics.
- On x86, `get_cpu_features()` does lazy initialization:
  - Read `g_cpu_features`.
  - If already initialized, return it.
  - Otherwise query CPUID leaf 0 for maximum supported leaf, then leaf 1 for SSE2/SSSE3/SSE4.1 and `OSXSAVE`.
  - If `OSXSAVE` is present, call `xgetbv()` and only enable AVX/AVX2/AVX-512 bits if the OS has enabled the relevant register state.
  - Cache and return the computed mask.
- `blake3_compress_in_place` and `blake3_compress_xof` choose the best single-block backend in descending order: AVX-512, SSE4.1, SSE2, then portable.
- `blake3_xof_many` has special handling for `outblocks == 0` because the current assembly implementation is documented as always producing at least one block. On non-Windows x86 with AVX-512 enabled it dispatches to `blake3_xof_many_avx512`; otherwise it loops over `blake3_compress_xof`.
- `blake3_hash_many` chooses the best batched backend in descending order: AVX-512, AVX2, SSE4.1, SSE2, NEON, then portable.
- `blake3_simd_degree` mirrors the dispatch order and reports the effective lane count `16`, `8`, `4`, or `1`.

## Dependencies
- Standard headers: `stdbool.h`, `stddef.h`, `stdint.h`.
- `blake3_impl.h` for constants, feature macros, and backend prototypes.
- `_MSC_VER` builds include `Windows.h` for interlocked operations.
- x86 builds use compiler intrinsics or inline assembly from `<intrin.h>` / `<immintrin.h>`.
- Compile-time feature masks:
  - `BLAKE3_NO_AVX512`
  - `BLAKE3_NO_AVX2`
  - `BLAKE3_NO_SSE41`
  - `BLAKE3_NO_SSE2`
  - `BLAKE3_USE_NEON`
  - `BLAKE3_TESTING`
  - `BLAKE3_ATOMICS`

## Integration points
- This file is the primary bridge between higher-level BLAKE3 code and the backend-specific implementations in:
  - `blake3_portable.c`
  - `blake3_neon.c`
  - `blake3_sse2.c` or `blake3_sse2_x86-64_unix.S`
  - SSE4.1 / AVX2 / AVX-512 backends declared in `blake3_impl.h`
- `blake3_simd_degree()` informs higher-level tree hashing code how much parallelism is available.
- `BLAKE3_TESTING` deliberately exposes the CPU feature cache to tests so dispatch behavior can be forced.

## Risks
- The non-atomic fallback leaves a documented potential data race around `g_cpu_features`; the comment explicitly points TSAN users at `-DBLAKE3_ATOMICS=1`.
- NEON runtime detection is absent; non-x86 `get_cpu_features()` returns `0`, so ARM dispatch relies entirely on `BLAKE3_USE_NEON` being correct at compile time.
- `blake3_xof_many` has an ABI-specific caveat: the assembly implementation cannot represent zero output blocks, so callers depend on this wrapper’s guard.
- AVX and AVX-512 enablement depends on both hardware CPUID bits and OS-managed register state from `xgetbv()`. Any bug here would route execution into unsupported instructions and crash.

## Test/build signals
- The file contains an explicit testing hook: `g_cpu_features` is only `static` outside `BLAKE3_TESTING`, allowing tests to override it.
- The code is designed to build across MSVC and GCC/Clang, with separate intrinsic and inline-assembly paths.
- Feature disabling macros (`BLAKE3_NO_*`) provide build-time ways to trim unsupported backends.
- The TSAN comment is a direct signal that dispatch caching has been exercised under race-detection tooling.
