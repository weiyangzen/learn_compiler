# Chunk Research: chunk_5392b772a940_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 5581-11248

## Scope

This chunk is a generated section of Rust AArch64 SVE intrinsic wrappers in `core_arch`. It starts inside the already-declared `svcmpgt_wide_u32` body, contains the scalar wrapper `svcmpgt_wide_n_u32`, and then covers comparison, logical, count, tuple-construction, conversion, division, dot-product, duplication, XOR, reduction, exponent/extension, sign/zero-extension, and tuple-get wrapper families. It ends at the documentation for `svget3_s64`, before that function body and the remaining `svget3` family continue in the next chunk.

Every visible public wrapper is annotated with `#[target_feature(enable = "sve")]`, `#[inline]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`; most hardware-backed functions also carry `#[cfg_attr(test, assert_instr(...))]` expectations. The APIs are thin, lane-width-specialized Rust front ends over SVE LLVM intrinsics and helper wrappers elsewhere in the same generated module.

## APIs

Visible API families:

- Comparison wrappers: tail of `svcmpgt_wide_u32`, `svcmpgt_wide_n_u32`; full `svcmple_*` and `svcmplt_*` sets for `f32`, `f64`, signed integer, unsigned integer, scalar `_n`, and wide signed/unsigned element-width forms; `svcmpne_*` for float, signed, unsigned, scalar `_n`, and visible signed wide forms; and `svcmpuo_*` unordered float comparisons.
- Boolean/logical and bit-count wrappers: `svcnot_{s,u}{8,16,32,64}_{m,x,z}` and `svcnt_{f,s,u}{8/16/32/64}_{m,x,z}` plus `svcntb`, `svcnth`, `svcntw`, `svcntd`, pattern forms, and `svcntp_b{8,16,32,64}`.
- Vector packing and tuple creation: `svcompact_{f32,f64,s32,s64,u32,u64}` and `svcreate{2,3,4}_{f,s,u}*` for scalable tuple values.
- Numeric conversion: `svcvt_*_{m,x,z}` between `f32`/`f64`, signed 32/64-bit integers, and unsigned 32/64-bit integers.
- Arithmetic division: `svdiv_*` and `svdivr_*` for `f32`, `f64`, signed 32/64-bit integers, and unsigned 32/64-bit integers, including predicated `_m`, `_x`, `_z`, and scalar `_n` wrappers.
- Dot products: `svdot_lane_{s,u}{32,64}` with const lane index bounds, `svdot_{s,u}{32,64}`, and scalar `_n` variants.
- Duplication/broadcast: `svdup_lane_*`, `svdup_n_*` for predicates and scalar vector types, predicated `svdup_n_*_{m,x,z}`, `svdupq_lane_*`, and `svdupq_n_*` quadword constructors for bool, float, signed, and unsigned element types.
- XOR and XOR reduction: `sveor_b_z`, `sveor_{s,u}{8,16,32,64}_{m,x,z}`, scalar `_n` variants, and `sveorv_{s,u}{8,16,32,64}` reductions to scalar integers.
- Extension/extract operations: `svexpa_{f32,f64}`, `svext_{f,s,u}*<IMM3>`, signed `svextb`/`svexth`/`svextw` widening-within-lane wrappers, unsigned zero-extension equivalents, and the beginning of `svget2_*`/`svget3_*` tuple extraction via const `IMM_INDEX`.

The signatures consistently expose SVE newtypes such as `svbool_t`, `svfloat32_t`, `svint32_t`, `svuint32_t`, and tuple types like `svfloat32x2_t`. Unsigned APIs often call signed LLVM intrinsics or signed wrappers after converting with `.as_signed()` and convert results back with `.as_unsigned()`.

## Control Flow

The control flow is intentionally shallow and generated:

- Base `_m` or direct forms declare an `unsafe extern "unadjusted"` LLVM intrinsic with a `link_name`, convert predicate and unsigned argument representations as needed, call it inside `unsafe`, and return the converted result.
- Scalar `_n` forms usually duplicate a scalar with `svdup_n_*` and tail-call the vector form.
- `_x` forms usually call the `_m` form with the original active input or equivalent passthrough semantics.
- `_z` forms usually synthesize zeroing semantics by selecting zero into inactive lanes with `svsel_*` or by passing a zero vector as the inactive operand.
- Less-than and less-or-equal comparisons mostly reuse greater-than/greater-or-equal wrappers with operands swapped.
- Tuple constructors use `crate::intrinsics::simd::scalable::sve_tuple_create`; tuple getters use `sve_tuple_get` after `static_assert_range!` index validation.
- Const-immediate APIs such as `svdot_lane_*`, `svext_*`, and `svget*_*` enforce visible compile-time ranges with `static_assert_range!` before passing the const to LLVM or scalable tuple helpers.

There is no stored control state, looping, or branching beyond these wrapper delegations and compile-time range assertions.

## State And Data Model

This chunk owns no mutable global state. State is represented entirely by SVE vectors, predicates, tuple wrappers, and scalar immediate arguments passed through public functions.

Important data-model details:

- Predicate widths are normalized through `.sve_into()` to concrete forms such as `svbool2_t`, `svbool4_t`, `svbool8_t`, or full `svbool_t`, depending on element width.
- Predicated `_m`, `_x`, and `_z` wrappers encode inactive-lane policy in arguments rather than maintaining state.
- Unsigned operations are frequently ABI-compatible with signed scalable vector types and rely on representation-preserving conversions.
- `svdupq_n_*` uses fixed-size NEON-like vector aliases, `crate::mem::transmute`, `svundef_*`, `llvm.vector.insert.*`, and `svdupq_lane_*` to build repeated quadword patterns across the scalable vector.
- Boolean `svdupq_n_b*` constructs integer quadword vectors and compares them against zero under `svptrue_b*` predicates to produce `svbool_t`.

## Dependencies

This chunk depends heavily on earlier and later definitions in the same module:

- SVE type aliases/newtypes and conversion traits/methods: `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, vector tuple types, `.sve_into()`, `.as_signed()`, and `.as_unsigned()`.
- Helper wrappers outside this exact range, including many compare helpers (`svcmpge_*`, `svcmpgt_wide_u32`, signed wide compare helpers), selection helpers (`svsel_*`), predicate helpers (`svptrue_b*`), undefined-vector helpers (`svundef_*`), and table lookup helpers (`svtbl_*`).
- Scalar duplication functions in this same chunk are dependencies for many `_n` wrappers, while earlier lines in the file may call them too.
- Macros and intrinsics infrastructure: `static_assert_range!`, `crate::intrinsics::simd::scalable::{sve_tuple_create,sve_tuple_get}`, `crate::mem::transmute`, and `unsafe extern "unadjusted"` LLVM link names.
- LLVM AArch64 SVE intrinsics such as `llvm.aarch64.sve.cmple.wide.*`, `cmpne`, `fcmpuo`, `cnt`, `compact`, `fcvt/scvtf/ucvtf/fcvtzs/fcvtzu`, `fdiv/sdiv/udiv`, `sdot/udot`, `dup`, `eor`, `eorv`, `ext`, `sxt*`, and `uxt*`.

## Risks

- The chunk boundaries split real functions: line 5581 is inside `svcmpgt_wide_u32`, and line 11248 is only the doc for `svget3_s64`. Any merged report must reconcile these with adjacent chunks to avoid misattributing API ownership.
- Many wrappers are unsafe at the implementation boundary even though most public functions are safe. Correctness depends on exact LLVM `link_name`, ABI signature, predicate width, and signed/unsigned representation conversions.
- Generated repetition makes copy/generator mistakes hard to spot. A wrong intrinsic suffix such as `nxv4i32` versus `nxv2i64`, wrong predicate width, or wrong assert instruction would silently affect only one specialization.
- `_z` wrappers for division and XOR use helper selection/zeroing before calling `_m`; any mismatch with Arm ACLE inactive-lane semantics would be systematic across element widths.
- Const-index APIs depend on `static_assert_range!`; if const validation or LLVM immediate lowering changes, out-of-range lane/extract indexes could become compile errors or backend errors in different ways.
- `svdupq_n_*` relies on `transmute` from Rust arrays into fixed SIMD vector aliases plus insertion into scalable vectors. Layout assumptions are local compiler/target contracts rather than ordinary Rust data-layout guarantees.
- Some visible link names are unusual enough to merit adjacent verification during merge, notably `llvm.aarch64.sve.eor.z.nvx16i1` and the `fexpa` link names with trailing spaces in their string literals.

## Unresolved Cross-Chunk References

- The full declaration and doc block for `svcmpgt_wide_u32` begin before line 5581; only its final extern block close, call, and closing brace are in this chunk.
- `svcmple_*` and `svcmplt_*` call comparison helpers such as `svcmpge_*` and `svcmpgt_*` that are defined in earlier chunks.
- Many `_z`, duplication, and boolean construction wrappers call helpers outside this chunk, including `svsel_*`, `svptrue_b*`, `svundef_*`, and `svtbl_*`.
- The `svget3` family continues after line 11248. The body of `svget3_s64` and unsigned `svget3` variants are outside this chunk.
- This generated file's imports, type definitions, test macros, feature gates, and surrounding module context are outside the line range and must be consulted for a complete per-file report.
