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
