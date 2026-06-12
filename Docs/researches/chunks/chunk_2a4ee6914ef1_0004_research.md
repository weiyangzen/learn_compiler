# Chunk Research: chunk_2a4ee6914ef1_0004

Source path: `sources/gcc/gcc/config/i386/i386-expand.cc`  
Line range: 27925-28267

## Scope

This chunk contains the end of a ternary-logic expansion helper, GF2P8AFFINE matrix constants and a matrix-loading helper, AVX2/SSE vector permutation helpers for truncation and BF16/SF conversion, the GFNI scalar bit-reversal expander, and the generated-GC include at the end of the file.

## APIs and Entry Points

- `ix86_vgf2p8affine_shift_matrix (rtx src, rtx count, enum rtx_code code) -> rtx`
  - Builds a vector constant representing an 8-bit GF2P8AFFINE matrix for byte-wise shifts or rotates.
  - Supported `code` values are `ASHIFT`, `ASHIFTRT`, `LSHIFTRT`, `ROTATE`, and `ROTATERT`.
  - Requires `count` to be an integer RTX with nonzero low 3 bits; `shift = INTVAL (count) & 7` must be in `[1, 7]`.
  - Returns a forced register containing a `CONST_VECTOR` in the same machine mode as `src`.

- `ix86_expand_trunc_with_avx2_noavx512f (rtx output, rtx input, machine_mode cvt_mode) -> void`
  - Emits a vector permutation sequence to narrow a vector without AVX512F support, for example `v4di -> v4si`.
  - Constructs an `expand_vec_perm_d` descriptor and delegates to `ix86_expand_vec_perm_const_1`.
  - Emits the lowpart of the permutation target into `output`.

- `ix86_expand_vector_sf2bf_with_vec_perm (rtx dest, rtx src) -> void`
  - Implements SF-to-BF vector truncation using vector permutation.
  - Handles `V16SFmode`, `V8SFmode`, and `V4SFmode`, mapping them to `V32BFmode`, `V16BFmode`, and `V8BFmode`.
  - Uses `targetm.vectorize.vec_perm_const` with a one-input permutation.

- `ix86_expand_vector_bf2sf_with_vec_perm (rtx dest, rtx src) -> void`
  - Implements BF-to-SF vector extension using vector permutation.
  - Handles `V16BFmode`, `V8BFmode`, and `V4BFmode`, mapping them to `V32BFmode`, `V16BFmode`, and `V8BFmode`.
  - Uses a zero vector as operand 0 and source data as operand 1, with a two-input permutation.

- `ix86_expand_gfni_bitreverse (rtx dest, rtx src) -> void`
  - Implements `bitreverse<mode>2` using the GFNI `gf2p8affineqb` operation plus byte swaps and lane extraction.
  - Supports scalar integer modes visible from the control flow: `QI`, `HI`, `SI`, `DI`, likely `TI`, and word-size-dependent larger-than-word modes.

## Constants and Local Data

- `matrix_ashift`, `matrix_lshiftrt`, `matrix_ashiftrt`, `matrix_rotate`, and `matrix_rotatert` are `static const uint64_t[8]` lookup tables.
- Index 0 is unused/zero for all tables; valid runtime shift/rotate counts are 1 through 7 after masking by `& 7`.
- Each 64-bit matrix is later decomposed into eight byte constants with `(ma >> ((i % 8) * 8)) & 0xff`, repeated across all lanes of the destination vector mode.

## Control Flow

- Lines 27925-27930 finish a preceding helper by forcing `tmp2` into a register if needed, building a four-element `rtvec` of `tmp0`, `tmp1`, `tmp2`, and `idx`, and emitting an `UNSPEC_VTERNLOG` move into `target`.
- `ix86_vgf2p8affine_shift_matrix`:
  - Reads `mode` from `src`.
  - Masks the integer shift count to three bits and asserts it is nonzero.
  - Selects one matrix table based on the `rtx_code`.
  - Allocates an `rtvec` with one element per vector lane.
  - Fills each element with a `QImode` integer derived from the selected 64-bit matrix, cycling every 8 lanes.
  - Creates and forces a `CONST_VECTOR` into a register.
- `ix86_expand_trunc_with_avx2_noavx512f`:
  - Validates that `input` and `cvt_mode` have the same byte size, that `output` and `cvt_mode` have the same inner mode, and that `input` is register-like.
  - Creates a one-operand vector permutation over `cvt_mode`.
  - Initializes default identity indices, then maps the output elements to every `in_innersize / out_innersize` element of the widened conversion mode.
  - Asserts that `ix86_expand_vec_perm_const_1` succeeds, then emits a lowpart move to the narrower output.
- `ix86_expand_vector_sf2bf_with_vec_perm`:
  - Chooses a BF vector permutation mode that has the same total storage as the SF source reinterpreted as BF elements.
  - Builds selector indices `(2 * i + 1) % nelt`, selecting the high BF half of each SF element.
  - Reinterprets `src` as the BF permutation mode and emits a one-operand constant permutation.
  - Moves the lowpart of the permuted target to `dest`.
- `ix86_expand_vector_bf2sf_with_vec_perm`:
  - Chooses a wider BF permutation mode for the BF source.
  - Builds a two-input selector alternating from operand 0 and operand 1: even positions pull from the zero vector and odd positions pull from the source operand.
  - Emits the constant permutation and moves its lowpart into `dest`.
- `ix86_expand_gfni_bitreverse`:
  - First normalizes scalar input into a vector form suitable for `V16QImode` GFNI operation.
  - For modes larger than `UNITS_PER_WORD`, it splits the input into low/high word-sized pieces, places them in vector lanes, then interleaves low `V2DI` lanes.
  - For non-`DI` modes at or below word size, it widens sub-`SI` values through a register and inserts them into lane 0 of a `V4SImode` vector.
  - For `DI`, it concatenates the source with zero into a `V2DImode` vector.
  - Builds a constant `V16QImode` affine matrix vector containing powers of two, materializes it through constant memory, and emits `gen_vgf2p8affineqb_v16qi`.
  - For `QI`, it extracts the first `SImode` lane, takes its `QImode` lowpart, writes `dest`, and returns.
  - For other modes, it copies the GFNI result lowpart to a scalar target mode selected from `SImode`, `DImode`, or the original mode depending on size and `TARGET_64BIT`.
  - For modes larger than `UNITS_PER_WORD`, it extracts the second processed half, byte-swaps both halves, zero-extends them to the destination mode, shifts the first half up by the target precision, ORs the halves, emits the result, and returns.
  - For `HI`, it narrows the scalar target to `HImode`; for `SI`, it emits `gen_bswapsi2`; otherwise it emits a generic `BSWAP` set.

## State and Side Effects

- These helpers mutate RTL instruction stream state through `emit_move_insn` and `emit_insn`.
- Temporary compiler RTL state is allocated through `gen_reg_rtx`, `gen_rtx_*`, `gen_rtvec`, `rtvec_alloc`, `CONST0_RTX`, `force_reg`, `force_const_mem`, and `validize_mem`.
- Assertions (`gcc_assert`) and `gcc_unreachable` encode preconditions rather than recoverable runtime behavior.
- The matrix constants are static immutable file-local state.
- `#include "gt-i386-expand.h"` at the end connects this source file to GCC generated GC/root metadata.

## Dependencies

- GCC RTL primitives and modes: `rtx`, `rtvec`, `machine_mode`, `scalar_mode`, `GET_MODE`, `GET_MODE_SIZE`, `GET_MODE_INNER`, `GET_MODE_NUNITS`, `GET_MODE_PRECISION`, `QImode`, `HImode`, `SImode`, `DImode`, `TImode`, vector modes such as `V16QImode`, `V4SImode`, `V2DImode`, `V32BFmode`, `V16BFmode`, and `V8BFmode`.
- i386 expand/pattern generators: `gen_vgf2p8affineqb_v16qi`, `gen_vec_setv4si_0`, `gen_vec_interleave_lowv2di`, `gen_sse2_pshufd`, `gen_bswapdi2`, and `gen_bswapsi2`.
- Vector permutation infrastructure: `expand_vec_perm_d`, `ix86_expand_vec_perm_const_1`, `vec_perm_builder`, `vec_perm_indices`, and `targetm.vectorize.vec_perm_const`.
- Target feature and ABI globals/macros: `TARGET_64BIT`, `TARGET_SSE4_1`, and `UNITS_PER_WORD`.
- Generic RTL constants and constructors: `const0_rtx`, `CONST0_RTX`, `GEN_INT`, `gen_int_mode`, `gen_rtx_CONST_VECTOR`, `gen_rtx_VEC_CONCAT`, `gen_rtx_VEC_SELECT`, `gen_rtx_PARALLEL`, `gen_rtx_SET`, `gen_rtx_BSWAP`, `gen_rtx_ZERO_EXTEND`, `gen_rtx_ASHIFT`, and `gen_rtx_IOR`.

## Risks and Edge Cases

- `ix86_vgf2p8affine_shift_matrix` asserts that the masked count is 1 through 7. Callers must handle zero or multiples of 8 elsewhere.
- `ix86_vgf2p8affine_shift_matrix` assumes `count` is an integer constant RTX; nonconstant counts would make `INTVAL (count)` invalid.
- Matrix byte extraction cycles every eight lanes, so correctness depends on GFNI treating each byte independently and on the selected vector mode having byte lanes compatible with the constant vector.
- `ix86_expand_trunc_with_avx2_noavx512f` depends on `cvt_mode` having equal total size to the input and the output inner mode. A mismatched mode reaches `gcc_assert`.
- The truncation permutation uses `in_innersize / out_innersize`; this assumes an exact integral ratio and a narrowing operation.
- Both BF16/SF permutation helpers assert that `targetm.vectorize.vec_perm_const` succeeds. The switch limits accepted source modes, but target hook support is still required.
- The SF-to-BF helper selects odd BF halfwords from the SF bit pattern. This is a truncating bit-level conversion path, not a rounded FP conversion path in this chunk.
- `ix86_expand_gfni_bitreverse` uses different extraction sequences depending on `TARGET_SSE4_1`; non-SSE4.1 paths rely on `pshufd 0xaa` to get the needed high processed word.
- In `ix86_expand_gfni_bitreverse`, target scalar mode selection changes under `TARGET_64BIT`; sub-32-bit and non-64-bit targets route through `SImode`.
- Larger-than-word bitreverse reconstruction depends on the ordering of interleaved halves, GFNI byte output layout, byte swaps, and the final shift/OR sequence. Neighboring tests or patterns are needed to confirm the intended endian semantics for every scalar mode.

## Unresolved Cross-Chunk References

- The helper ending at lines 27925-27930 starts before this chunk; names and setup for `tmp0`, `tmp1`, `tmp2`, `idx`, `mode`, and `target` are outside the visible range.
- Call sites and machine description patterns that invoke `ix86_vgf2p8affine_shift_matrix`, `ix86_expand_trunc_with_avx2_noavx512f`, `ix86_expand_vector_sf2bf_with_vec_perm`, `ix86_expand_vector_bf2sf_with_vec_perm`, and `ix86_expand_gfni_bitreverse` are not visible here.
- Definitions and target-specific behavior for `ix86_expand_vec_perm_const_1` and the i386 `targetm.vectorize.vec_perm_const` hook are outside this chunk.
- The generated pattern functions used by `ix86_expand_gfni_bitreverse` come from GCC machine descriptions or generated headers, not this range.
- Feature gating for GFNI, AVX2, AVX512F absence, BF16 modes, and SSE4.1 is not visible here; this chunk assumes callers only enter these helpers when target features and modes are valid.
- The contents and generation contract of `gt-i386-expand.h` are not visible in this source range.
