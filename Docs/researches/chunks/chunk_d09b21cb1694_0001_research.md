# Chunk Research: chunk_d09b21cb1694_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 1-4722

## Scope

This chunk opens the AVX-512F x86 intrinsic wrapper module and covers the first large block of public intrinsics through `_mm512_maskz_fnmadd_ps`. The implementation is almost entirely stateless, inline wrapper code that maps Intel intrinsic APIs onto Rust SIMD vector operations, target-feature-gated functions, and test-time instruction assertions.

The imported dependencies at the top are broad for the full oversized file: `arch::asm`, `core_arch::{simd::*, x86::*}`, `intrinsics::simd::*`, `fmaf32`, `fmaf64`, `mem`, `ptr`, `core::hint::unreachable_unchecked`, and test-only `stdarch_test::assert_instr`. Within this chunk, the dominant dependencies are SIMD vector aliases and helpers (`i32x16`, `f64x8`, `simd_add`, `simd_select_bitmask`, etc.), x86 vector types (`__m512`, `__m512d`, `__m512i`, `__m256*`, `__m128*`), mask types (`__mmask16`, `__mmask8`), existing lower-width intrinsics from other x86 modules, and LLVM/platform intrinsics such as `vmaxps`, `vminpd`, and `simd_fma`.

## APIs Covered

The exported APIs in this chunk are AVX-512F base intrinsics plus AVX-512VL masked 256-bit and 128-bit variants:

- Absolute value: `_mm512_abs_epi32`, `_mm512_abs_epi64`, 256-bit/128-bit masked variants for integer lanes, and `_mm512_abs_ps`/`_mm512_abs_pd` plus masked forms for full-width floating lanes.
- Masked moves: `_mm{512,256,}_mask[z]_mov_epi32`, `_mm{512,256,}_mask[z]_mov_epi64`, `_mm{512,256,}_mask[z]_mov_ps`, and `_mm{512,256,}_mask[z]_mov_pd`.
- Addition and subtraction: signed integer 32/64-bit, `ps`, and `pd` forms, with full-width unmasked APIs plus lower-width masked and zero-masked forms.
- Multiplication and division: signed low-32-to-64 multiply (`mul_epi32`), 32-bit low multiply (`mullo_epi32`), emulated 64-bit low multiply (`mullox_epi64`, 512-bit only in this chunk), unsigned low-32-to-64 multiply (`mul_epu32`), floating multiply/divide for `ps`/`pd`, and mask/zero-mask variants.
- Min/max: signed and unsigned integer min/max for 32/64-bit lanes, floating min/max for `ps`/`pd`, and lower-width masked variants.
- Square root: `sqrt_ps`/`sqrt_pd` full-width and lower-width masked/zero-masked forms.
- Fused operations: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, and the beginning of `fnmadd` for `ps`/`pd` width families. The chunk ends after `_mm512_maskz_fnmadd_ps`, so the `fnmadd` family continues in the next chunk.

Most public functions are marked `#[inline]`, `#[target_feature(enable = "avx512f")]` for 512-bit AVX-512F forms, or `#[target_feature(enable = "avx512f,avx512vl")]` for 128/256-bit VL forms. Stable APIs use `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`. Many pure SIMD wrappers are `pub const fn` and carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`; floating min/max and sqrt wrappers that call non-const backend intrinsics are plain `pub fn`.

## Control Flow

There is no module-level mutable control flow. Each intrinsic is a straight-line wrapper inside a small `unsafe` block:

- Unmasked operations reinterpret input vector types into typed lane vectors with methods such as `as_i32x16`, `as_f64x8`, or `as_u64x8`, apply one SIMD operation, then convert back with `transmute` or `.as_m512i()`.
- Merge-masked APIs compute the operation result first, then call `simd_select_bitmask(k, computed, src)` so unset mask lanes retain `src`.
- Zero-masked APIs compute the operation result first, then select against the appropriate zero vector (`i32x16::ZERO`, `f32x8::ZERO`, `_mm512_setzero_ps()`, etc.).
- 512-bit full operations often define the canonical implementation, while 256-bit and 128-bit AVX-512VL masked functions call existing lower-width intrinsics such as `_mm256_add_ps`, `_mm_mul_epi32`, `_mm_min_pd`, or `_mm_fmadd_ps`.
- Fused mask forms have operand-specific merge semantics: `mask_*` variants usually preserve `a` on inactive lanes, `mask3_*` variants preserve `c`, and `maskz_*` variants preserve zero.

The only nontrivial lane selection logic is in alternating fused add/sub operations. `fmaddsub` and `fmsubadd` compute both `add = a*b + c` and `sub = a*b - c` via `simd_fma`, then use `simd_shuffle!` to interleave lanes according to Intel's alternating add/sub semantics. For example, 512-bit `ps` uses 16-lane shuffles; 512-bit `pd` uses 8-lane shuffles.

## State

This chunk has no persistent state, no globals, no heap allocation, and no I/O. All state is transient vector values inside function bodies. Semantically important transient state includes:

- Mask bits supplied as `__mmask16` for 16 x 32-bit lanes and `__mmask8` for 8 x 64-bit lanes or lower-width VL operations.
- Typed lane views created from opaque vector types before arithmetic or selection.
- Zero vectors used as inactive-lane replacements for `maskz` functions.
- Intermediate fused-operation values (`add`, `sub`) used only for alternating fused add/sub results.

## Dependencies And Lowering

The wrappers depend on Rust's platform-intrinsics layer to lower generic SIMD operations to the expected x86 instructions. Test-only `assert_instr` attributes document and verify intended machine instruction families such as `vpabsd`, `vmovdqa32`, `vpaddd`, `vpmuldq`, `vdivps`, `vmaxps`, `vminpd`, `vsqrtps`, and fused `vfmadd`/`vfmsub*` instruction families.

Integer operations use generic SIMD arithmetic/comparison helpers (`simd_add`, `simd_sub`, `simd_mul`, `simd_imax`, `simd_umin`, etc.). Floating add/sub/mul/div wrappers use generic SIMD operations where simple IEEE arithmetic is sufficient. Floating min/max deliberately call backend intrinsics (`vmaxps`, `vmaxpd`, `vminps`, `vminpd`) with `_MM_FROUND_CUR_DIRECTION`, likely to preserve x86 min/max NaN and signed-zero behavior rather than Rust's generic min/max semantics.

Some functions delegate outside this file chunk:

- Existing SSE/AVX functions such as `_mm256_abs_epi32`, `_mm_abs_epi32`, `_mm256_mullo_epi32`, `_mm_div_pd`, `_mm_fmadd_pd`, and setzero helpers come from `core_arch::x86::*` imports or other sections of stdarch.
- `simd_fma`, `simd_fsqrt`, `simd_fabs`, `simd_select_bitmask`, `simd_shuffle!`, and vector lane aliases come from `core_arch::simd` and `intrinsics::simd`.
- `vmaxps`, `vminps`, `vmaxpd`, and `vminpd` are low-level x86 intrinsic bindings not defined in this chunk.

## Behavior Notes

Integer absolute value is implemented as a lane-wise comparison against zero followed by negation for negative lanes. This matches two's-complement wrapping behavior for the minimum signed value, where the result remains the same bit pattern.

Signed low-32-to-64 multiply (`_mm512_mul_epi32`) extracts the low signed 32-bit value from each 64-bit lane through casts, sign-extends to 64-bit lanes, and multiplies. Unsigned low-32-to-64 multiply masks each 64-bit lane with `u32::MAX` before multiplication. `mullo_epi32` keeps only the low 32 bits by doing 32-bit SIMD multiplication. `mullox_epi64` uses generic 64-bit SIMD multiply and includes documentation warning that it may lower to a sequence rather than a native single instruction.

Floating sqrt wrappers are not const and call `simd_fsqrt`; zero-masked variants use setzero helpers rather than typed `ZERO` constants for some vector widths. Floating min/max wrappers are also not const because they use explicit x86 backend min/max intrinsics.

## Risks

- Mask-width correctness is central. `__mmask16` is used for 16 x 32-bit `ps`/`epi32` lanes; `__mmask8` is used for 8 x 64-bit `pd`/`epi64` lanes and all 128/256-bit AVX-512VL wrappers. A wrong mask type would silently change lane selection behavior or API compatibility.
- Const wrappers contain `unsafe` transmute/reinterpretation. Their correctness depends on vector lane types having exactly the expected layout and width.
- Floating min/max cannot be naively rewritten to generic Rust comparisons without risking observable differences for NaN, signed zero, and exception/rounding behavior.
- The alternating fused operations are shuffle-sensitive. Any lane-index change in `fmaddsub`/`fmsubadd` would swap add/sub parity and produce valid-looking but wrong results.
- Fused operations use `simd_fma` plus negated operands for subtracting forms. This preserves fused semantics but depends on backend lowering and on negation being applied to the intended operand (`c` for `fmsub`, `a` for `fnmadd`).
- Lower-width masked wrappers rely on preexisting 128/256-bit unmasked implementations outside this chunk. Bugs or target-feature requirements in those dependencies affect this chunk's APIs.
- `assert_instr` comments for fused operations acknowledge that different compilers/backends may choose different operand-order encodings or even an equivalent `vfmadd` spelling for a subtracting operation. Tests should check semantic instruction family expectations rather than overly specific encodings.

## Unresolved Cross-Chunk References

- The file continues immediately after line 4722 with `_mm512_mask3_fnmadd_ps`; the `fnmadd` family is incomplete in this chunk and must be resolved with the next chunk.
- Imports `asm`, `fmaf32`, `fmaf64`, `mem`, `ptr`, and `unreachable_unchecked` are not materially used in lines 1-4722 and are likely consumed by later sections of `avx512f.rs`.
- Many delegated lower-width APIs (`_mm256_*`, `_mm_*`) are defined outside this chunk or earlier/later in other x86 source files. Their exact target-feature annotations and semantics are cross-file dependencies.
- The backend intrinsic definitions for `vmaxps`, `vminps`, `vmaxpd`, `vminpd`, and constants such as `_MM_FROUND_CUR_DIRECTION` are outside this chunk.
- Test coverage referenced by `#[cfg_attr(test, assert_instr(...))]` is macro-driven and external to this source chunk.
