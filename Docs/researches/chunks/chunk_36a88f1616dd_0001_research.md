# Chunk Research: chunk_36a88f1616dd_0001

Source path: `sources/gcc/gcc/config/aarch64/arm_neon.h`  
Line range: 1-8681

## Scope And Purpose

This chunk is the opening third of GCC's public AArch64 NEON intrinsic header. It establishes the include guard, enables a local target option scope for base SIMD, imports scalar and private AArch64 vector type definitions, defines internal lane helper macros, then exports a large set of `__extension__ extern __inline` intrinsic wrappers.

The visible API surface covers:

- Base vector arithmetic and logical intrinsics from `vadd_*` through `vsub*`, `vqadd*`, `vqsub*`, `vqabs*`, `vqneg*`, `vqdmulh*`, and `vqrdmulh*`.
- Lane creation/access/update helpers: `vcreate_*`, `vget_lane_*`, `vgetq_lane_*`, `vset_lane_*`, `vsetq_lane_*`, and `vcombine_*`.
- Multiply-accumulate/subtract, widening, narrowing, pairwise, shift-narrow, reciprocal estimate, test, table lookup, and structure lane store families.
- "Optimal implementations" beginning at line 6523 for `vabd`, `vabs`, scalar `vaddd`, reductions `vaddv`, bit select `vbsl`, ARMv8.1-A RDMA intrinsics, AES intrinsics, absolute compare families, equality comparisons, greater/less comparisons, and zero-comparison families.
- The chunk ends inside the `vclez - vector` section after the declaration/attributes for the next `uint8x16_t` wrapper, so the `vclezq_s8` function body and subsequent comparison intrinsics are cross-chunk continuations.

## Header Setup And Internal Macros

Lines 27-37 define `_AARCH64_NEON_H_`, push GCC options, set `#pragma GCC target ("+nothing+simd")`, include `<stdint.h>`, `<arm_private_fp8.h>`, and `<arm_private_neon_types.h>`, and register the header through `#pragma GCC aarch64 "arm_neon.h"`. The private type header is a hard dependency for vector typedefs such as `int8x8_t`, tuple types such as `int8x8x2_t`, scalar aliases such as `float16_t`, and internal SIMD pointer cast types such as `__builtin_aarch64_simd_qi`.

Lines 39-40 define integer constant casts used later by helper constructors and scalar comparison constants. Lines 42-162 define families of `__aarch64_vdup*_lane*` macros. These are internal dispatch shims that concatenate type suffixes and call `vdup*_n_*` on a lane extracted with `__aarch64_vget_lane_any`. Many public duplicate-by-lane intrinsics are outside this chunk, so these macros are unresolved producers for later chunks.

Lines 165-193 define lane counting, lane bounds checking, endian-aware lane remapping, lane extraction, and lane setting:

- `__AARCH64_NUM_LANES` derives lane count from vector object size.
- `__AARCH64_LANE_CHECK` delegates immediate/index validity to `__builtin_aarch64_im_lane_boundsi`.
- `__aarch64_lane` reverses logical indices under `__AARCH64EB__`; little-endian keeps the requested index unchanged.
- `__aarch64_vget_lane_any` and `__aarch64_vset_lane_any` use GNU statement expressions, run the lane check, apply endian remapping, and read or update the vector element.

These macros are central state-free helpers: they do not keep global state, but they enforce ABI-visible lane numbering behavior and compile-time diagnostics for all lane wrappers in this chunk and later chunks.

## API Families And Control Flow

Most functions are one-basic-block inline wrappers. Control flow is normally a direct return of a GNU vector expression, an AArch64 target builtin, or a compound literal. There are no loops, allocations, or persistent mutable globals in this chunk.

Base arithmetic and logical wrappers start at line 196. Simple same-width operations such as `vadd_*`, `vaddq_*`, `vdiv*`, `vmul*`, `vand*`, `vorr*`, `veor*`, `vbic*`, `vorn*`, `vsub*`, and many comparison functions use native GNU vector operators (`+`, `-`, `*`, `/`, `&`, `|`, `^`, comparisons). Widening, narrowing, saturating, halving, rounded, high-half, and scalar forms call `__builtin_aarch64_*` entry points.

Lane APIs at lines 2591-2984 expose typed wrappers around the lane macros. `vget_lane_*` and `vgetq_lane_*` return scalar elements; `vset_lane_*` and `vsetq_lane_*` return a copy of the vector with one element replaced. The important control-flow dependency is the macro-level bounds check before the element access/update. `vcombine_*` at lines 2992-3083 builds 128-bit vectors from two 64-bit halves by calling `__builtin_aarch64_combine*`-style builtins.

The "temporary inline asm implementations" label at line 3090 names a block that is currently implemented mostly through AArch64 builtins in the visible source. It covers `vaba*`, `vabal*`, `vabd*`, reductions, multiply-accumulate/subtract, `vmovl`, `vmovn`, shift/narrow operations, reciprocal estimate, polynomial insert/shift, `vtst`, and structure lane stores. Although the comment mentions inline asm, the visible bodies are builtin calls and small vector composition helpers.

Structure lane stores at lines 5553-6217 (`vst2_lane_*`, `vst2q_lane_*`, `vst3_lane_*`, `vst3q_lane_*`, `vst4_lane_*`, `vst4q_lane_*`) are the first functions with visible memory side effects. They cast user pointers to internal `__builtin_aarch64_simd_*` pointer types and call `__builtin_aarch64_st{2,3,4}_lane*` variants. They do not perform runtime null, alignment, or alias checks in this header; correctness is delegated to the intrinsic contract and backend code generation.

Table intrinsics at lines 6295-6518 cover `vqtbl1*`, `vqtbx1*`, and legacy `vtbl{1,2,3,4}_*`/`vtbx2_*`. The legacy forms construct temporary 128-bit or tuple vectors using `vcombine_*` and zero vectors from `vcreate_*` before calling `qtbl`/`qtbx` builtins. These functions are local examples of intra-header API dependencies: earlier `vcombine_*` and `vcreate_*` wrappers are used as implementation helpers, not only as exported APIs.

The "optimal implementations in approved order" section starts at line 6523. It reintroduces some families in a maintained order and uses newer or more direct builtins where appropriate. Examples include `vabds_f32`, `vabdd_f64`, vector `vabd*`, `vabs*`, scalar `vabsd_s64`, `vaddd_*`, `vaddv*`, `vbsl*`, ARMv8.1-A `vqrdmlah*`/`vqrdmlsh*`, AES `vaeseq_u8`/`vaesdq_u8`/`vaesmcq_u8`/`vaesimcq_u8`, polynomial 64-bit multiply, and comparison families.

Target-feature-gated sections use nested pragma option scopes. Lines 7006-7259 push `+nothing+rdma` for ARMv8.1-A rounded doubling multiply-add/subtract intrinsics and then pop it. Lines 7265 onward push `+nothing+aes` for AES wrappers. The AES scope has not visibly closed by line 8681, so the pop and any next feature section are cross-chunk concerns.

## State And Data Semantics

The header has no runtime global state. State consists of:

- Compiler option state managed by `#pragma GCC push_options`, `#pragma GCC target`, and later `pop_options`.
- Macro namespace state for internal helpers; this chunk defines helpers but does not reach the file-end cleanup `#undef` block.
- Value state inside inline wrappers, limited to parameters, return values, local temporaries for table lookups, and temporary tuple/vector values.
- Memory state in `vst{2,3,4}{q}_lane_*`, where pointed-to storage is written by backend builtins.

Comparison wrappers return all-ones masks or zero masks, either by casting GNU vector comparison results to unsigned vector mask types or by scalar ternaries returning `-1`, `-1ll`, or zero. This mask convention is an ABI/API contract for NEON intrinsics and is repeated across `vceq`, `vceqz`, `vcge`, `vcgez`, `vcgt`, `vcgtz`, `vcle`, and `vclez`.

Endian handling is concentrated in the lane macros. Direct vector expressions and most builtins operate on GCC vector semantics; lane public APIs remap through `__aarch64_lane` where an architectural lane index is required.

## Dependencies

Visible source dependencies:

- `<stdint.h>` for fixed-width scalar integer types.
- `<arm_private_fp8.h>` and `<arm_private_neon_types.h>` for AArch64 scalar/vector/tuple typedefs and internal builtin pointer types.
- GCC GNU C extensions: `__extension__`, statement expressions, vector subscripting, vector arithmetic/comparison operators, compound literals, `extern __inline`, and attributes `__always_inline__`, `__gnu_inline__`, `__artificial__`.
- GCC AArch64 target builtins such as `__builtin_aarch64_saddlv8qi`, `__builtin_aarch64_st2_lanev4hf`, `__builtin_aarch64_qtbl1v8qi_*`, `__builtin_aarch64_reduc_plus_scal_*`, `__builtin_aarch64_sqrdmlah*`, and crypto builtins.
- Target option pragmas for base SIMD, RDMA, and AES feature subsets.

Internal dependencies within this chunk:

- `vget_lane_*` and `vset_lane_*` depend on the lane macros.
- `vabd_f64` calls `vabdd_f64` and `vget_lane_f64`.
- Legacy table functions call earlier `vcombine_*` and `vcreate_*` wrappers.
- Zero-comparison and scalar/vector comparison families rely on constants from `__AARCH64_INT64_C` for 64-bit signed comparisons.

## Risks And Maintenance Notes

- The header is highly repetitive and generated-looking. Any manual edit can easily introduce a mismatch between suffix, vector type, builtin name, signedness overload suffix, or return mask type.
- Lane-bound behavior depends on `__builtin_aarch64_im_lane_boundsi` and macro statement expressions. If a wrapper bypasses these macros, it can produce inconsistent diagnostics or wrong big-endian lane selection.
- Big-endian lane reversal is subtle: direct vector indexing in helper macros is intentionally remapped, while builtin calls may expect architectural or GCC vector ordering depending on the builtin.
- Store-lane wrappers cast public scalar pointers to internal SIMD pointer types and trust the backend. Type-based aliasing, alignment assumptions, and null pointers are not defended in the header.
- Scalar saturating/absolute operations contain edge-case overflow semantics. For example `vabsd_s64` intentionally casts through unsigned to avoid problematic signed negation behavior and references a testcase in comments.
- Feature pragma balancing is cross-chunk-sensitive. This chunk opens the base SIMD option scope at line 30 and opens feature scopes later; it does not contain the final file cleanup or all corresponding pops.
- The chunk boundary splits a function declaration sequence at lines 8679-8681. A per-file merge must reconcile this with the next chunk before summarizing the complete comparison API.

## Unresolved Cross-Chunk References

- Public duplicate-by-lane APIs using `__aarch64_vdup*_lane*` macros are defined later, outside this line range.
- File-end cleanup is outside this chunk: the `#undef` cleanup for internal macros, final `#pragma GCC pop_options`, and closing include guard are not visible here.
- The AES target-option scope opened before `vaes` wrappers has not visibly closed within this chunk.
- The `vclez - vector` family is incomplete at the chunk boundary. The next chunk should include the continuation beginning with the `uint8x16_t` wrapper whose declaration/attributes start at lines 8679-8681, likely followed by remaining `vclezq_*` and scalar less/equal-zero families.
- Additional architecture extension sections after AES, plus BF16, dot-product, SHA, SM4, FP16/FML, I8MM, and final polynomial reinterpret helpers seen elsewhere in the file are not part of this chunk.
