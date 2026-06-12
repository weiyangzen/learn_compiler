# Research: sources/gcc/gcc/config/i386/avx512vlintrin.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cfb350aa5509_0001: lines 1-8864
- chunk_c4224fd925a3_0002: lines 8865-13929

## Synthesized Findings

### chunk_cfb350aa5509_0001 lines 1-8864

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


### chunk_c4224fd925a3_0002 lines 8865-13929

# Chunk Research: chunk_c4224fd925a3_0002

Source path: `sources/gcc/gcc/config/i386/avx512vlintrin.h`
Line range: 8865-13929

## Scope

This chunk covers the tail of the main AVX-512VL intrinsic section and the whole AVX-512VL+AVX-512CD tail section of `avx512vlintrin.h`. It consists almost entirely of `extern __inline` wrappers and, under non-optimized builds, macro equivalents that expose 128-bit and 256-bit AVX-512VL intrinsics through GCC `__builtin_ia32_*` hooks.

The range starts in the middle of `_mm256_maskz_sll_epi64`; its declaration and opening lines are in the previous chunk. The final lines close the AVX512VLCD option block and the `_AVX512VLINTRIN_H_INCLUDED` header guard.

## APIs Exposed

The chunk exposes or completes these AVX-512VL families:

- Variable and immediate permutes: `_mm256_mask[z]_permutexvar_ps`, `_mm256_permutexvar_pd`, integer `_mm256[_mask[z]]_permutexvar_epi32/epi64`, `_mm256[_mask[z]]_permutex_epi64`, `_mm256[_mask[z]]_permutex_pd`, and alias `_mm256_permutexvar_ps(A, B)` to `_mm256_permutevar8x32_ps((B), (A))`.
- Variable permute-within-lane: `_mm[256]_mask[z]_permutevar_ps/pd` and immediate `_mm[256]_mask[z]_permute_ps/pd`.
- Integer multiplication: `_mm[256]_mask[z]_mullo_epi32`, `_mm[256]_mask[z]_mul_epi32`, and `_mm[256]_mask[z]_mul_epu32`.
- Predicate mask comparisons for signed/unsigned 32-bit and 64-bit integers, plus `ps`/`pd` floating comparisons: named fixed predicates such as `cmpneq`, `cmplt`, `cmpge`, `cmple`, and generic `_mm[256][_mask]_cmp_*_mask(..., P)`.
- Insert/extract and 128-lane shuffles: `_mm256_insert[f/i]32x4`, `_mm256_extract[f/i]32x4_*`, `_mm256_shuffle_[f/i]32x4`, and `_mm256_shuffle_[f/i]64x2`, with masked and zero-masked forms.
- Scalar-immediate vector transforms: fixup immediate, logical/arithmetic shifts, ternary logic, roundscale, getmant, rotate left/right, alignr, shuffle epi32, and `cvtps_ph` masked conversions.
- Gather/scatter memory APIs for float, double, epi32, and epi64 with i32 or i64 indices: `_mm[256]_mmask_i{32,64}gather_*`, `_mm[256][_mask]_i{32,64}scatter_*`.
- AVX512CD + VL APIs after line 13651: mask broadcasts `_mm[256]_broadcastm[b/w]_*`, leading-zero count `_mm[256][_mask[z]]_lzcnt_epi32/epi64`, and conflict-detection `_mm[256][_mask[z]]_conflict_epi32/epi64`.
- Compatibility aliases for round conversion names: `_mm[256]_mask[z]_cvt_roundps_ph` map directly to `_mm[256]_mask[z]_cvtps_ph`.

All function wrappers use `__attribute__ ((__gnu_inline__, __always_inline__, __artificial__))`; the macro forms are selected by the surrounding `#ifdef __OPTIMIZE__` conditional and duplicate the same builtin calls with explicit casts.

## Control Flow

There is no runtime branching in this chunk. Control flow is compile-time only:

- In optimized builds, immediate-taking intrinsics are emitted as inline functions so argument types are checked and the builtin receives constants directly.
- In non-optimized builds, the `#else` block replaces many immediate-taking inline functions with macros. The macros cast operands and immediate arguments before calling the same builtins, preserving intrinsic usability when GCC cannot inline immediate arguments in the same way.
- The primary AVX512VL option block is unwound at lines 13646-13649 if `__DISABLE_AVX512VL__` was set earlier in the header.
- A second option block is opened at lines 13651-13655 when either `__AVX512CD__` or `__AVX512VL__` is not already enabled. It pushes target options for `"avx512vl,avx512cd"` and defines `__DISABLE_AVX512VLCD__`, then closes at lines 13925-13927.
- Line 13929 closes the file-level include guard.

## State and Semantics

The wrappers are stateless from a C runtime perspective. Their observable behavior is determined by arguments, masks, immediate values, target-feature pragmas, and the lowering behavior of the corresponding GCC builtins.

Mask conventions are consistent across the chunk:

- Unmasked forms usually pass `(__mmask8) -1` or `0xFF`, enabling all lanes in the relevant 128-bit or 256-bit VL operation.
- `_mask_` forms pass the caller mask and a merge source, normally parameter `W`/`__W` or the first operand for some three-operand operations.
- `_maskz_` forms pass the caller mask and a zero vector from `_mm_avx512_setzero_*` or `_mm256_avx512_setzero_*`, or use builtin `*_maskz` variants where the GCC backend provides them.
- Some unmasked forms pass an undefined merge operand such as `_mm256_avx512_undefined_pd()` where inactive lanes are impossible because the mask is all ones.

Immediate operands are forwarded as `const int`, `(int)`, `(unsigned int)`, or `(unsigned char)` depending on the ISA operation. `getmant` combines `_MM_MANTISSA_SIGN_ENUM` and `_MM_MANTISSA_NORM_ENUM` as `(__C << 2) | __B`. The actual validity/range checking of immediate controls and gather/scatter scale values is delegated to the builtin front end/backend.

Gather wrappers return a vector and preserve inactive lanes from `__v1_old`. Scatter wrappers return `void` and may write only lanes enabled by the mask. Unmasked scatter wrappers use `(__mmask8) 0xFF`; for operations with fewer than eight data lanes, high mask bits are ignored by the builtin semantics.

## Dependencies

This chunk depends on declarations and typedefs established earlier in the same header and in the included x86 intrinsic stack:

- Vector and mask types: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__mmask8`, `__mmask16`, and internal vector casts such as `__v4si`, `__v8si`, `__v2di`, `__v4di`, `__v4sf`, `__v8sf`, `__v2df`, and `__v4df`.
- Helper constructors: `_mm_avx512_setzero_ps/pd/si128`, `_mm256_avx512_setzero_ps/pd/si256`, and undefined helpers such as `_mm256_avx512_undefined_pd`.
- Enum types `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM`.
- GCC target pragmas and feature macros `__AVX512VL__`, `__AVX512CD__`, `__DISABLE_AVX512VL__`, and `__DISABLE_AVX512VLCD__`.
- GCC backend builtins including `permvar*`, `vpermil*`, `pmul*`, `cmp*`, `ucmp*`, `cmpps/cmppd`, `insert/extract`, `shuf*`, `fixupimm*`, shift/rotate/alignment, gather/scatter, `vcvtps2ph`, `vplzcnt*`, `vpconflict*`, and mask broadcast builtins.

The alias `_mm256_permutexvar_ps(A, B)` depends on `_mm256_permutevar8x32_ps`, which is not defined in this chunk and must be supplied by an earlier chunk/header.

## Risks

- The chunk begins mid-definition of `_mm256_maskz_sll_epi64`; line-local research cannot fully verify the function signature or opening brace without the previous chunk.
- The `#ifdef __OPTIMIZE__` split duplicates a large number of APIs as inline functions and macros. Any future edit must keep both sides behaviorally identical, including casts, merge operands, and mask values.
- Macro forms can evaluate arguments according to macro expansion rules and provide weaker type diagnostics than inline functions. This is intentional for intrinsics but risky for side-effecting arguments.
- Many APIs require immediate constants or restricted scale values. The wrappers do not locally validate ranges; diagnostics and correctness rely on GCC builtin constraints.
- Gather/scatter wrappers expose raw `void *` / `void const *` addresses and index vectors. Type correctness, alignment assumptions, aliasing behavior, fault behavior, and scale validity are all delegated to the builtin and target ISA semantics.
- Several unmasked wrappers use zero or undefined merge operands with all-lane masks. That is correct only if the builtin treats every active lane as overwritten; changing mask constants or lane widths would make these merge operands observable.
- The AVX512VLCD target-option block is opened after the main AVX512VL block is popped. Incorrect macro state around `__DISABLE_AVX512VL__` or `__DISABLE_AVX512VLCD__` would leak target options outside the header.

## Unresolved Cross-Chunk References

- The start of `_mm256_maskz_sll_epi64` is before line 8865; the previous chunk owns its declaration and should confirm the function boundary.
- Header-level definitions for setzero/undefined helpers, mask/vector typedefs, mantissa enums, and initial target-option push are outside this range.
- `_mm256_permutevar8x32_ps` is referenced by a compatibility macro but not defined here.
- Earlier chunks likely contain unmasked variants and companion operations for the same intrinsic families; the merged per-file report should reconcile naming symmetry and any missing mask forms across chunk boundaries.

