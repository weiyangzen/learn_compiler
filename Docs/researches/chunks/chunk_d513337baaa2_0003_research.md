# Chunk Research: chunk_d513337baaa2_0003

Source path: `sources/gcc/gcc/config/i386/avx512fintrin.h`
Line range: 16431-16607

## Scope

This chunk is the final portion of GCC's AVX-512F intrinsic header. It finishes the 64-bit integer horizontal-reduction helpers, defines double-precision floating-point horizontal-reduction helpers, then tears down the local reduction macro and closes the AVX-512F target-option guard and include guard.

The range starts in the body of `_mm512_mask_reduce_and_epi64`, after its masked input preparation was defined in the previous chunk. It then covers:

- `_mm512_mask_reduce_or_epi64`
- signed 64-bit min/max reductions and masked variants
- unsigned 64-bit min/max reductions and masked variants
- double-precision add/multiply reductions and masked variants
- double-precision min/max reductions and masked variants
- final `#undef __MM512_REDUCE_OP`
- final `__DISABLE_AVX512F__` cleanup and `_AVX512FINTRIN_H_INCLUDED` close

## APIs

All public entry points in this chunk are `extern __inline` functions with GCC intrinsic-header attributes `__gnu_inline__`, `__always_inline__`, and `__artificial__`.

The integer APIs operate on `__m512i` and return scalar `long long` or `unsigned long long`:

- `_mm512_mask_reduce_or_epi64(__mmask8 __U, __m512i __A) -> long long`
- `_mm512_reduce_min_epi64(__m512i __A) -> long long`
- `_mm512_reduce_max_epi64(__m512i __A) -> long long`
- `_mm512_mask_reduce_min_epi64(__mmask8 __U, __m512i __A) -> long long`
- `_mm512_mask_reduce_max_epi64(__mmask8 __U, __m512i __A) -> long long`
- `_mm512_reduce_min_epu64(__m512i __A) -> unsigned long long`
- `_mm512_reduce_max_epu64(__m512i __A) -> unsigned long long`
- `_mm512_mask_reduce_min_epu64(__mmask8 __U, __m512i __A) -> unsigned long long`
- `_mm512_mask_reduce_max_epu64(__mmask8 __U, __m512i __A) -> unsigned long long`

The floating-point APIs operate on `__m512d` and return scalar `double`:

- `_mm512_reduce_add_pd(__m512d __A) -> double`
- `_mm512_reduce_mul_pd(__m512d __A) -> double`
- `_mm512_mask_reduce_add_pd(__mmask8 __U, __m512d __A) -> double`
- `_mm512_mask_reduce_mul_pd(__mmask8 __U, __m512d __A) -> double`
- `_mm512_reduce_min_pd(__m512d __A) -> double`
- `_mm512_reduce_max_pd(__m512d __A) -> double`
- `_mm512_mask_reduce_min_pd(__mmask8 __U, __m512d __A) -> double`
- `_mm512_mask_reduce_max_pd(__mmask8 __U, __m512d __A) -> double`

The chunk also redefines the local implementation macro `__MM512_REDUCE_OP(op)` twice: first for 64-bit integer min/max reductions, then for double arithmetic reductions, then again for double min/max reductions.

## Control Flow

The visible functions are straight-line inline implementations with no branches or loops. Masked functions first replace inactive lanes with an operation-specific identity value, then invoke the active `__MM512_REDUCE_OP` macro.

For 64-bit integer min/max reductions, the macro performs a tree reduction across eight lanes:

1. `_mm512_shuffle_i64x2(__A, __A, 0x4e)` swaps 256-bit halves.
2. `_mm512_min_epi64`, `_mm512_max_epi64`, `_mm512_min_epu64`, or `_mm512_max_epu64` combines the original vector with the shuffled vector.
3. `__builtin_shuffle` on `__v8di` permutes lane pairs across 128-bit positions.
4. A second vector min/max combines those pairs.
5. A second `__builtin_shuffle` swaps adjacent 64-bit lanes.
6. A final vector min/max produces a vector with the scalar reduction in lane 0, returned as `__T6[0]`.

For double add/multiply reductions, the macro reduces eight doubles by extracting high and low 256-bit halves, combining them with vector `+` or `*`, extracting high and low 128-bit halves, combining again, then reducing the last two scalar lanes with `__T6[0] op __T6[1]`.

For double min/max reductions, the macro follows the same 512-to-256-to-128 tree shape but uses `_mm256_min_pd`, `_mm256_max_pd`, `_mm_min_pd`, and `_mm_max_pd`. It then swaps the two remaining lanes with `__builtin_shuffle` and returns lane 0 of the final min/max.

At the end of the file, `__MM512_REDUCE_OP` is undefined. If this header temporarily enabled AVX-512F earlier, `__DISABLE_AVX512F__` is undefined and `#pragma GCC pop_options` restores the previous target options. The include guard is then closed.

## State and Invariants

There is no persistent runtime state. The only mutable-looking state is local SSA-style temporaries (`__T1` through `__T8`) and masked reassignment of parameter `__A`.

Important invariants:

- Masked reductions use identity elements for inactive lanes: `0` for OR/add/max unsigned, `1` for multiply, all ones for AND/unsigned min, `__LONG_LONG_MAX__` for signed min, `-__LONG_LONG_MAX__ - 1` for signed max, `+inf` for double min, and `-inf` for double max.
- The integer min/max macro assumes exactly eight 64-bit lanes in `__m512i` and indexes the final `__v8di` vector at element 0.
- The double macros assume exactly eight 64-bit floating-point lanes in `__m512d`, reduced through two `__m256d` halves and then two `__m128d` halves.
- `__MM512_REDUCE_OP` is intentionally reused for several unrelated macro bodies; each `#undef`/`#define` pair controls the meaning of following functions.
- The final `#undef __MM512_REDUCE_OP` prevents the private helper macro from leaking to users after including the header.
- Header availability depends on the surrounding include guard and target-option machinery outside this chunk.

## Dependencies

This chunk depends on AVX-512F vector types, masks, and helper intrinsics defined earlier in this header or in related x86 intrinsic headers:

- vector and mask types: `__m512i`, `__m512d`, `__m256d`, `__m128d`, `__v8di`, `__mmask8`
- mask movement helpers: `_mm512_maskz_mov_epi64`, `_mm512_mask_mov_epi64`, `_mm512_maskz_mov_pd`, `_mm512_mask_mov_pd`
- constants: `_mm512_set1_epi64`, `_mm512_set1_pd`, `__LONG_LONG_MAX__`, `__builtin_inf()`
- integer shuffles and reductions: `_mm512_shuffle_i64x2`, `_mm512_min_epi64`, `_mm512_max_epi64`, `_mm512_min_epu64`, `_mm512_max_epu64`
- double extraction and min/max helpers: `_mm512_extractf64x4_pd`, `_mm256_extractf128_pd`, `_mm256_min_pd`, `_mm256_max_pd`, `_mm_min_pd`, `_mm_max_pd`
- GCC vector extensions and builtins: vector arithmetic on `__m256d`/`__m128d`, vector element indexing, and `__builtin_shuffle`
- preprocessor state from earlier in the file: `__DISABLE_AVX512F__`, `#pragma GCC push_options`, and the include guard `_AVX512FINTRIN_H_INCLUDED`

## Risks

- The chunk starts at line 16431 inside `_mm512_mask_reduce_and_epi64`; its input identity setup is outside the requested range. A standalone reader could miss that inactive AND lanes are filled with all ones before the visible macro call.
- `__MM512_REDUCE_OP` is a heavily overloaded local macro. Moving functions across macro redefinitions or omitting an `#undef` would silently change generated semantics.
- Mask identity values are operation-specific. A wrong inactive-lane value would only affect masked calls and could be missed by tests that use full masks.
- Signed and unsigned 64-bit min/max share the same lane type cast path but call different intrinsic names. Accidentally using signed helpers for `_epu64` would break values above `LLONG_MAX`.
- Floating-point min/max semantics depend on the underlying `_mm*_min_pd` and `_mm*_max_pd` behavior, including NaN and signed-zero handling. Replacing these with scalar comparisons may not be equivalent.
- The double add/multiply reductions use vector arithmetic operators rather than named intrinsics. This relies on GCC vector extension semantics in system headers.
- The final target-option pop must remain paired with earlier push/disable logic. Removing it can leak AVX-512F target options into subsequent included code.

## Unresolved Cross-Chunk References

- The full body of `_mm512_mask_reduce_and_epi64` begins before line 16431.
- The preceding `__MM512_REDUCE_OP` definition for 64-bit integer add/multiply/and/or reductions is before this chunk.
- Type definitions and most primitive intrinsics used here are declared earlier in `avx512fintrin.h` or in included x86 intrinsic headers.
- The opening include guard and the earlier `__DISABLE_AVX512F__`/`#pragma GCC push_options` setup are outside this chunk.
- Tests or generated documentation that validate these intrinsic wrappers are outside the requested range.
