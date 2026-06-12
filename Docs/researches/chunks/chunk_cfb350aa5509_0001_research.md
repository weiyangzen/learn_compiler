# Chunk Research: chunk_cfb350aa5509_0001

Source path: `sources/gcc/gcc/config/i386/avx512vlintrin.h`  
Line range: 1-8864

## Scope And Role

This chunk is the first 8,864 lines of GCC's x86 AVX-512VL intrinsic header. It is included only through `immintrin.h`, where `avx512fintrin.h` and `avx512cdintrin.h` are included first and AVX-512BW/DQ/VL companion headers are included later. The chunk defines the AVX-512VL target option wrapper and a very large set of always-inline public `_mm*` and `_mm256*` intrinsic APIs for 128-bit and 256-bit vector forms of AVX-512 operations.

The visible APIs are generated-style C inline wrappers around GCC `__builtin_ia32_*` target builtins. They expose AVX-512 mask and zero-mask semantics for lower vector widths, plus some unmasked forms implemented either by all-ones masks or by direct GNU vector operations.

## APIs

The chunk contains 1,771 visible intrinsic function entry points by simple line scan. Major API families visible in this range include:

- Header setup and helpers at lines 24-111:
  - Direct-include rejection unless `_IMMINTRIN_H_INCLUDED` is set.
  - Header guard `_AVX512VLINTRIN_H_INCLUDED`.
  - Conditional `#pragma GCC push_options` and `#pragma GCC target("avx512vl")` when `__AVX512VL__` is not already enabled.
  - Internal aliases `__mmask32`, `__v4si_u`, `__v8si_u`, `__v2di_u`, and `__v4di_u`.
  - Undefined and zero helpers for 128-bit integer and 256-bit float/double/integer values.
- Masked move, aligned load/store, unaligned load/store, and blend operations for `pd`, `ps`, `epi64`, and `epi32` values, starting around lines 113-1070.
- Floating-point add/sub, min/max, mul/div, sqrt, reciprocal, reciprocal square-root, getexp, scalef, and fused multiply-add/sub families across 128-bit and 256-bit widths.
- Integer add/sub, logic, abs, min/max, comparisons, test/testn masks, variable shifts, scalar-count shifts, rotates, and ternary/permutation support.
- Conversion families:
  - FP/int conversion wrappers such as `cvtpd_epu32`, `cvttps_epi32`, `cvttpd_epu32`, `cvtepi32_pd`, `cvtepu32_ps`, and `cvtpd_ps`.
  - Narrowing conversion wrappers from 32-bit and 64-bit integers down to 8/16/32-bit lanes, including signed saturating (`cvtsepi*`) and unsigned saturating (`cvtusepi*`) variants and masked store-to-memory variants.
  - Sign/zero extension wrappers such as `cvtepi8_epi32`, `cvtepu16_epi64`, and related 128/256-bit mask forms.
  - Half-precision-to-single conversion wrappers `*_cvtph_ps` near lines 8600-8700.
- Broadcast/set1 wrappers for scalar-to-vector and 128-bit lane broadcasts.
- Compress/expand and compressstore/expandload wrappers for float, double, 32-bit integer, and 64-bit integer lanes.
- Two-source variable permutation wrappers (`permutex2var`) for integer, float, and double data, including `_mask`, `_mask2`, and `_maskz` variants.

This range does not yet enter the later `#ifdef __OPTIMIZE__` and macro fallback section, which starts after this chunk at line 9787.

## Control Flow

Runtime control flow is intentionally absent. Each intrinsic is a single inline expression or a single builtin call. All branching is compile-time or instruction-selection behavior:

- The top-level preprocessor path either uses existing target options or temporarily enables `avx512vl` for this header.
- Masked wrappers pass a merge vector to the builtin; inactive lanes preserve that vector.
- Mask-zero wrappers pass a zero vector helper or a builtin-specific maskz builtin so inactive lanes become zero.
- Unmasked wrappers generally pass `(__mmask8) -1` to select all lanes. Some logic wrappers such as `_mm256_or_epi32`, `_mm_or_epi64`, and related XOR/OR forms use direct GNU vector `|` or `^` expressions instead of a masked builtin.
- Memory wrappers either cast pointers to exact vector pointer types for aligned load/store builtins or to `_u` alias vector types for unaligned accesses.
- Store wrappers have side effects through the user-provided pointer but no additional local state or error handling.

The chunk ends mid-family: line 8864 is only the attribute line for `_mm256_maskz_sll_epi64`, whose signature and body start at line 8865 in the next chunk.

## State

There is no mutable global state. State visible in this chunk consists of type aliases and inline function bodies. Temporary values are limited to:

- Self-initialized local variables inside the undefined helpers, with diagnostics temporarily suppressing `-Winit-self`.
- Function parameters such as merge vectors (`__W` or `__O`), masks (`__U` or `__M`), source vectors (`__A`, `__B`, `__X`, `__Y`, `__I`), immediates where present outside this range, and memory pointers (`__P`).

The intrinsic semantics are delegated to compiler builtins and to GCC's vector type system; no software emulation state is maintained here.

## Dependencies

This header depends on the surrounding x86 intrinsic header stack:

- `immintrin.h` must include it; direct inclusion triggers an error.
- Earlier headers provide public vector types such as `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, mask types such as `__mmask8`, and private vector aliases such as `__v4sf`, `__v2df`, `__v8si`, `__v4di`, `__v8hi`, `__v4du`, and `__v2du`.
- Earlier AVX-512F helpers supply `_mm_avx512_setzero_ps()` and `_mm_avx512_setzero_pd()`, which are referenced repeatedly in this chunk but not defined here.
- GCC's x86 backend must implement the referenced `__builtin_ia32_*` names and map them to the correct AVX-512VL encodings.
- `#pragma GCC target("avx512vl")` and `#pragma GCC push_options` are GCC-specific; this header is not a standalone portable C implementation.

## Risks And Edge Cases

- Type and builtin signatures must stay exactly aligned. Many wrappers differ only by vector width, signedness, or element size, so a wrong cast can compile but select a semantically wrong instruction.
- Mask widths are mostly `__mmask8` even for 2-lane and 4-lane operations. Upper mask bits are expected to be ignored by the instruction/builtin, but API consumers may still pass them.
- Unaligned memory wrappers use `__may_alias__` one-byte-aligned vector aliases; aligned wrappers use normal vector pointer casts. Calling aligned load/store APIs with insufficient alignment remains a caller-visible hazard.
- Undefined helpers intentionally return indeterminate vector values. They are useful for pass-through operands where inactive lanes are not observed, but misuse can expose undefined values.
- The function order is not strictly grouped by user-facing category in later portions of the chunk; for example some min/div/mul and unpack/cvtph wrappers are interleaved. Merge tooling should not infer family completeness from local adjacency alone.
- The all-ones mask idiom `(__mmask8) -1` depends on the mask type truncating to the active mask width used by the builtin.
- The boundary at line 8864 is syntactically incomplete for the next intrinsic definition, so this chunk alone cannot be parsed as a complete header fragment.

## Unresolved Cross-Chunk References

- `_mm256_maskz_sll_epi64` begins at the chunk boundary and is completed in the next chunk.
- Subsequent AVX-512VL families after line 8864 include more permutation, immediate-control, gather/scatter, shuffle, roundscale/getmant, ternary logic, and macro fallback definitions; those are not covered here.
- The target option cleanup for `__DISABLE_AVX512VL__` and the final `_AVX512VLINTRIN_H_INCLUDED` guard close are outside this chunk.
- Definitions of `_mm_avx512_setzero_ps()`, `_mm_avx512_setzero_pd()`, common vector typedefs, and most mask type declarations are external to this file or in earlier included headers.
