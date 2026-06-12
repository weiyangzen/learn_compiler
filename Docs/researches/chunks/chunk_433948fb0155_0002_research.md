# Chunk Research: chunk_433948fb0155_0002

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/aarch64.spec.yml`
Line range: 8134-14223

## Scope

This chunk is the tail of the AArch64 NEON YAML specification used by `stdarch-gen-arm` to generate Rust ARM NEON intrinsic bindings. It begins mid-entry at the end of a high-half saturating shift/narrow definition and then defines a large set of scalar, vector, lane, table, crypto, conversion, reduction, load/store, and newer feature-gated AArch64 intrinsics through the end of the file.

The content is declarative YAML. Each top-level item describes one generated intrinsic family using a templated `name`, `doc`, `arguments`, `return_type`, attributes, type matrix, safety classification, and `compose` recipe. The compose recipes either lower directly to LLVM intrinsics via `LLVMLink`, expand through other generated NEON intrinsics, use portable SIMD operations/macros such as `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `simd_select`, and reductions, or use bit reinterpretation with `transmute`.

Major visible groups include:

- Reciprocal/square-root and rounding-related floating-point entries: `vsqrt`, `vrsqrts`, `vrecpe`, `vrecps`, `vrecpx`, `vrsqrte`, `vrnd32x`, `vrnd32z`, `vrnd64x`, and `vrnd64z`.
- Reinterpret, lane-copy, lane-set, combine, and extract helpers: `vreinterpret*`, `vcopy*`, `vcreate_f64`, `vset_lane_f64`, `vsetq_lane_f64`, `vget_high_f64`, `vget_low_f64`, `vcombine_f64`, and `vgetq_lane_f64`.
- Shift, narrow, insert, and saturating arithmetic families: `vrshl*`, `vrshr*`, `vrshrn_high*`, `vrsubhn_high*`, `vshl*`, `vshll_high*`, `vshrn_high*`, `vsli*`, `vsri*`, `vqabs*`, `vuqadd*`, `vsqadd*`, `vqshlu*`, `vslid_n_*`, and `vsrid_n_*`.
- Crypto extension intrinsics: SM3/SM4 (`vsm3partw1`, `vsm3partw2`, `vsm3ss1`, `vsm3tt*`, `vsm4ekey`, `vsm4e`), SHA3/SHA512 (`vrax1`, `vxarq_u64`, `vsha512h`, `vsha512h2`, `vsha512su0`, `vsha512su1`), CRC (`__crc32d`, `__crc32cd`), and JavaScript conversion (`__jcvt`).
- Vector permutation and table lookup families: `vtrn1`, `vtrn2`, `vzip1`, `vzip2`, `vuzp1`, `vuzp2`, `vtbl*`, `vtbx*`, `vqtbl*`, `vqtbx*`, and private LLVM-backed table lookup helpers.
- Fused multiply/add/subtract and widening multiply families: `vfma*`, `vfms*`, `vmls*`, `vmul*`, `vmull_high*`, `vmlal_high*`, `vmlsl_high*`, `vfmlal*`, and `vfmlsl*`.
- Comparison and conversion families: `vceqz*`, `vcge*`, `vcgez*`, `vcgtz*`, `vclt*`, `vcle*`, `vcled*`, `vtst*`, `vcvt*`, `vcvta*`, and `vcvtm*`.
- Reductions and pairwise operations: `vpadd*`, `vaddv*`, `vaddlv*`, `vmaxv*`, `vminv*`, `vpmin*`, `vpmax*`, `vpminnm*`, `vpmaxnm*`, and `vpmaxnm`/`vpminnm` vector variants.
- Memory access definitions: several `vst1*`, `vld1*`, and `vld4*` tuple/replicate entries with unsafe pointer safety.
- Newer feature-gated operations near the end: `vamax`, `vamin` under `faminmax`, `vluti2*`/`vluti4*` under `lut`, and `vscale*` under `fp8`.

## APIs And Data Defined

- The generated API surface is Rust intrinsic functions whose names are produced from templated YAML names such as `vrecpe{type[0]}`, `vzip1{neon_type[0].no}`, or `vluti4q_laneq_{neon_type[0]}_x2`.
- Each entry binds one or more concrete Rust signatures through the `types` matrix. Type rows cover scalar primitives (`i8`, `u64`, `f32`, `f64`, `f16`), vector aliases (`int8x8_t`, `float64x2_t`, `poly16x8_t`), and tuple/vector aggregate aliases (`uint8x16x4_t`, `float16x8x2_t`, etc.).
- Attributes define public stability and codegen requirements. Stable NEON entries use anchors such as `*neon-stable` and `*neon-stable-fp16`; unstable entries use `unstable` feature names such as `stdarch_neon_sm4`, `stdarch_neon_ftts`, `faminmax`, `neon-unstable-feat-lut`, and `neon-unstable-fp8`.
- Many APIs expose const-generic immediates through `static_defs`, typically `const N: i32`, `const LANE: i32`, `const INDEX: i32`, `const LANE1: i32, const LANE2: i32`, `const IMM2: i32`, `const IMM5: i32`, or `const IMM6: i32`.
- Const-generic argument order is preserved by `rustc_legacy_const_generics`, so call syntax compatibility depends on the numeric indexes in these attributes matching the generated function argument positions.
- Safety is mostly `safe`, but pointer-based load/store and feature-dependent lookup table entries use explicit unsafe safety metadata such as `safety: unsafe: [neon]`.
- Several entries are `visibility: private` helper intrinsics for table lookup (`vqtbl*`, `vqtbx*`) that expose direct LLVM links but are intended as implementation details for public wrappers.
- `big_endian_inverse: true` marks entries whose lane/order semantics require generator handling for big-endian targets, especially permutation, table, pairwise, crypto, and some scalar lane helper functions.

## Control Flow

The file itself contains no runtime branches, but its `compose` forms describe generated Rust implementation flow:

1. Input values and const-generic immediates enter a generated Rust intrinsic.
2. Immediate constraints are checked with `static_assert!` or `static_assert_uimm_bits!`.
3. The function either calls a linked LLVM intrinsic, calls another generated NEON intrinsic, performs a portable SIMD operation, builds a temporary vector/tuple, or reinterprets data with `transmute`.
4. For scalar wrappers, the common pattern is duplicate scalar inputs into a vector, call the vector intrinsic, and extract lane zero with `vget_lane_*`.
5. For lane variants, the common pattern is validate `LANE`, extract a lane from a scalar or vector operand, duplicate it to the target shape with `vdup*`, and call the vector form.
6. For high-half/narrow/widening forms, the common pattern is call a low/base intrinsic on extracted high lanes or duplicate scalar lane operands, then combine with an existing low vector via `vcombine*`.
7. For table and extended table lookup, public wrappers often assemble wider table tuples from smaller pieces, zero-fill missing table slots, compare indices against table bounds, then select either the lookup result or the original accumulator.

Representative direct LLVM lowering appears in reciprocal estimates/steps (`llvm.aarch64.neon.frecpe.*`, `frecps.*`, `frsqrte.*`, `frsqrts.*`), saturating arithmetic (`suqadd`, `usqadd`, `sqabs`, `sqshlu`), crypto (`llvm.aarch64.crypto.*`), table lookup (`llvm.aarch64.neon.tbl*`, `tbx*`), memory (`ld4r`, `st1x*`), conversions (`fcvt*`, `llvm.fptosi.sat.*`, `llvm.fptoui.sat.*`), and new extension intrinsics (`famax`, `famin`, `vluti*`, `fp8.fscale`).

## State And Data Effects

- Most generated functions are pure value transformations with no mutable state in the YAML. They operate on scalar/vector arguments and return computed scalar/vector values.
- Pointer-based `vld1*`, `vld4*`, and `vst1*` entries perform memory reads or writes in generated code. Their unsafe safety classification reflects pointer validity, alignment/size expectations, and target-feature requirements.
- Const-generic immediates are compile-time state that control lane selection, shift amounts, table indices, and crypto rotate/immediate forms. Invalid values should fail at compile time via static assertions.
- Floating-point entries depend on architecture rounding and instruction semantics, including current rounding mode for some `frint*`/round-to-integer entries and precise fused multiply-add/subtract behavior for `vfma*`/`vfms*`.
- Table lookup and extended table lookup entries preserve or zero data according to index bounds. `vtbx*` wrappers explicitly use masks and `simd_select` to keep accumulator lanes when indices are out of range.
- Reinterpret entries deliberately preserve bit patterns while changing Rust vector types. Their safety is marked safe because the generator is expected to emit well-sized vector type transmutations only.

## Dependencies

- The spec depends on YAML anchors defined earlier in the file, including stability, target-feature, endian, and architecture gates such as `*neon-stable`, `*neon-fp16`, `*neon-stable-fp16`, `*neon-unstable-f16`, `*target-not-arm64ec`, `*cfg-little-endian`, `*cfg-big-endian`, `*enable-fhm`, and extension-specific unstable anchors.
- Generated code depends on helper macros and functions from the stdarch generation/runtime environment: `static_assert!`, `static_assert_uimm_bits!`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `transmute`, `simd_select`, `simd_eq`, `simd_ge`, `simd_gt`, `simd_lt`, `simd_le`, `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_cast`, `simd_reduce_*`, and `vdup*`/`vget*`/`vcombine*` helpers.
- Many compose recipes call intrinsics defined outside this chunk or earlier within the same file, for example `vqshrun_n_*`, `vsqadd_*`, `vfma_*`, `vfms_*`, `vabd_*`, `vabal_*`, `vmlal_high_*`, `vmlsl_high_*`, `vmull_high_*`, `vqtbl*`, `vqtbx*`, and numerous lane duplicate/extract functions.
- Direct codegen depends on LLVM AArch64 intrinsic names and signatures. The YAML `LLVMLink` entries include arch selectors such as `aarch64,arm64ec`, but several fp16 and feature-specific entries are separately guarded away from ARM64EC.
- Feature-gated entries depend on target features including `neon`, `fp16`, `fhm`, `sm4`, `sha3`, `frintts`, `crc`, `aes`, `faminmax`, `lut`, `fp8`, and `jsconv`.
- Tuple load/store and table lookup entries depend on vector tuple layout conventions such as fields `a.0`, `a.1`, `a.2`, and `a.3` matching the generated tuple structs.

## Risks And Invariants

- Immediate validation is a central invariant. Wrong `static_assert` bounds or `static_assert_uimm_bits!` widths can generate functions that accept invalid lanes, shifts, table indices, or crypto immediates, producing LLVM verifier failures or wrong instructions.
- `rustc_legacy_const_generics` indexes must match argument order. A mismatch changes public call syntax or breaks compatibility for existing users of these intrinsics.
- Direct LLVM intrinsic signatures must match generated arguments and return types exactly. Several `LLVMLink` blocks override `arguments` or `return_type`; mistakes here are likely to surface as generator/codegen failures rather than ordinary Rust type errors.
- Endianness is a recurring hazard. Entries with `big_endian_inverse: true` and separate little/big-endian definitions must preserve architectural lane semantics on both endian modes.
- ARM64EC exclusions must remain aligned with LLVM/backend support. Many fp16/fhm entries include `*target-not-arm64ec`, while other LLVM links include `arm64ec`; inconsistent gating could expose unsupported intrinsics on one target.
- Safe wrappers that use `transmute` rely on exact size/layout equivalence between vector aliases. Adding a type row with a mismatched vector size would turn a declarative safe intrinsic into generated unsound or uncompilable Rust.
- Wrapper entries often recursively call similarly named generated functions. Name-template errors can accidentally call the wrapper itself or a wrong signedness/width variant.
- Table lookup wrappers are especially sensitive to signed versus unsigned index reinterpretation, zero-filled table extension, and out-of-range selection behavior. A wrong threshold such as 8, 16, 24, or 32 changes architectural `tbl`/`tbx` semantics.
- Pointer load/store entries are unsafe but still require correct pointer type lowering. Casting `a as _` and transmuting pointer element types must preserve LLVM intrinsic expectations.
- Several scalar floating-point f16 entries are unstable while vector fp16 variants are stable under different anchors. Stability and target-feature gates must not accidentally broaden or narrow the public API.
- The chunk begins in the middle of a previous top-level entry. Any analysis of the first visible `static_defs`/`types` block must account for the missing `name`, `doc`, and beginning of that entry in the preceding chunk.

## Unresolved Cross-Chunk References

- The first visible lines are the continuation of an entry that began before line 8134, likely a high-half saturating shift/narrow compose block. Its function name, documentation, and full type context are outside this chunk.
- YAML anchors and aliases referenced throughout this range are defined earlier in the file, so their complete expansion is not visible here.
- Many helper intrinsics called by `compose` are defined earlier in `aarch64.spec.yml` or in neighboring shared NEON spec files. This chunk cannot independently prove that every referenced `vdup*`, `vget*`, `vcombine*`, `vfma*`, `vfms*`, `vabd*`, or conversion helper exists with the expected signature.
- Generator semantics for `FnCall`, `LLVMLink`, `Identifier`, `Let`, `UnsafeSymbol`, `Symbol`, `assert_instr`, `big_endian_inverse`, and `safety` are outside this YAML chunk.
- The mapping from generated YAML entries to final Rust modules, tests, target attributes, and documentation is controlled by `stdarch-gen-arm` code outside this source slice.
- LLVM support for newer feature intrinsics (`faminmax`, `lut`, `fp8`, `jsconv`, SM3/SM4/SHA3/SHA512) must be verified against backend definitions outside this spec.
