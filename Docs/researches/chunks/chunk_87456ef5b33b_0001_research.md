# Chunk Research: chunk_87456ef5b33b_0001

Source: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml`
Line range: 1-7689

## Scope

This chunk covers the opening half of the shared ARM/AArch64 NEON generator spec. It defines global generator configuration, reusable YAML anchors for Rust attributes and target gating, and a long `intrinsics` list that expands into many public NEON APIs. The visible intrinsic records cover bitwise operations, arithmetic and comparisons, conversion and lane duplication/extraction, vector load/store families, dot-product/I8MM operations, min/max, pairwise add, and the beginning of signed saturating doubling multiply-long families. The chunk ends immediately after the `attr` block begins for `vqdmlsl{neon_type[1].noq}`, so that intrinsic body is incomplete here.

## APIs And Generated Intrinsic Families

- File-level generator APIs:
  - `arch_cfgs` declares an `aarch64` target with `target_feature: [neon]` and LLVM prefix `llvm.aarch64.neon`.
  - `auto_big_endian: true` enables generated big-endian shuffles for entries that opt into `big_endian_inverse`.
  - YAML anchors define reusable Rust attributes such as stability, instability, `cfg`, `cfg_attr`, `target_feature`, and test-only `assert_instr` gates.
- Stable and unstable feature anchors:
  - `neon-stable` and `neon-not-arm-stable` map non-ARM or generic entries to `stable(feature = "neon_intrinsics", since = "1.59.0")`.
  - FP16 entries use `stdarch_neon_fp16` stability for non-ARM paths, plus `neon-fp16`, `arm-fp16`, or `neon-unstable-f16` where scalar `f16` support remains unstable.
  - ARM-only entries often use `stdarch_arm_neon_intrinsics` unstable gates, while I8MM, FCMA, dotprod, and CRC have distinct unstable/stable feature anchors.
- Basic vector operations:
  - Bitwise `vand`, `vorr`, `veor` compose directly to `simd_and`, `simd_or`, and `simd_xor`.
  - Absolute difference `vabd` dispatches signed/unsigned/floating variants through `LLVMLink` to ARM and AArch64 intrinsics; FP16 variants add v8/fp16/arm64ec exclusions.
  - `vabdl` widens by calling `vabd` on the narrow input and then casting.
- Comparisons and predicates:
  - `vceq`, `vcgt`, `vclt`, `vcle`, `vcge`, and zero-compare FP16 forms use `simd_eq`, `simd_gt`, `simd_lt`, `simd_le`, `simd_ge`, or transmuted zero vectors.
  - `vtst` computes bitwise-and, constructs a zero vector of the matching integer lane type, and compares nonzero.
  - Absolute floating comparisons `vcagt`, `vcage`, `vcalt`, and `vcale` use LLVM links or argument reversal wrappers.
- Unary count/abs/negate/saturating operations:
  - `vabs`, scalar `vabs_h_f16`, `vneg`, `vqneg`, `vcls`, and `vclz` compose through portable SIMD ops, transmute wrappers, or ARM/AArch64 LLVM links where instruction semantics require them.
  - `vqadd` and `vqsub` use `simd_saturating_add` and `simd_saturating_sub`.
- Conversion and const-generic APIs:
  - `vcvt` records cover integer/floating conversion, fixed-point conversion with const `N`, and separate ARM versus non-ARM link names.
  - Const-generic entries add `rustc_legacy_const_generics`, `static_defs`, and `static_assert!` bounds such as `N >= 1 && N <= 32` or `N >= 1 && N <= 16`.
- Lane duplication and extraction:
  - `vdup` covers lane, laneq, scalar splat, and 64-bit special cases using `simd_shuffle!`, `static_assert_uimm_bits!`, `static_assert!(N == 0)`, or a direct identity path.
  - FP16 and scalar `f16` entries are split between vector FP16 stable gates and scalar `stdarch_neon_f16` unstable gates.
  - `vext` uses byte-oriented shuffle masks with different immediate widths by lane count and marks most entries `big_endian_inverse: true`.
- Multiply/add/subtract families:
  - `vmla`, `vmls`, `vmlal`, `vmlsl`, scalar `_n`, and lane forms compose from `simd_add`/`simd_sub`, `simd_mul`, widening `vmull`, and lane duplication helpers.
  - `vmul`, `vmull`, `vmull_n`, `vfma`, `vadd`, `vsub`, `vsubhn`, `vsubhn_high`, `vhadd`, `vhsub`, `vrhadd`, `vqdmull`, and `vqdmlal` families are present in this chunk.
  - Polynomial add for `poly*` and `p128` is modeled as XOR, not integer addition.
- Load/store APIs:
  - `vld1`, `vld2`, `vld3`, and `vld4` include whole-structure, lane, and duplicate load forms across integer, float, polynomial, FP16, and p64/AES-gated types.
  - `vst1`, `vst2`, `vst3`, and `vst4` include scalar-lane and multi-structure stores with ARM-specific LLVM links, AArch64 LLVM links, `read_unaligned`/`write_unaligned`, and interleaving/deinterleaving macros.
  - Unsafe memory-facing APIs are explicitly marked with `safety: unsafe: [neon]`.
- Dot-product, I8MM, min/max, and pairwise APIs:
  - `vusdot` and `vsudot` use `neon,i8mm` feature gating and construct indexed forms by reinterpreting and duplicating selected lanes.
  - `vdot` forms use `target_feature(enable = "neon,dotprod")`, unstable non-ARM dotprod attributes, and LLVM links or lane wrappers.
  - `vmax`, `vmin`, `vmaxnm`, and `vminnm` cover integer and floating variants using `simd_select` masks or LLVM links.
  - `vpadd` visible here covers floating pairwise add for `f32` and FP16.

## Control Flow

- The file is declarative YAML consumed by `stdarch-gen-arm`; runtime control flow is encoded as generator records rather than executable Rust.
- The generator flow implied by each record is:
  1. Expand `name`, `arguments`, `return_type`, `static_defs`, and each row under `types`.
  2. Attach reusable attributes from anchors plus local `FnCall` attributes.
  3. Emit safety and target-feature gates.
  4. Lower `compose` into Rust function bodies or LLVM intrinsic declarations/calls.
  5. Emit tests/assembly checks from `assert_instr` or `cfg_attr(... assert_instr ...)`.
- `compose` uses a small DSL:
  - `FnCall` emits ordinary function or macro calls.
  - `LLVMLink` declares one or more architecture-specific intrinsic links and then calls the generated private intrinsic wrapper.
  - `Let`, `Assign`, `Identifier`, `MethodCall`, and `Xor` model local statements or expressions.
  - `transmute`, `simd_cast`, `simd_shuffle!`, `simd_insert!`, and `simd_extract!` bridge NEON aliases, lane views, and SIMD vector primitives.
- Architecture control flow is encoded with attributes:
  - ARM-only paths use `target_arch = "arm"`, `enable-v7`, or `neon-v8`.
  - AArch64/arm64ec paths use `target-not-arm`, `neon-target-aarch64-arm64ec`, and LLVM links with `arch: aarch64,arm64ec`.
  - Some checks use little-endian-only predicates for instructions whose generated big-endian form differs.
- Many public unsigned or polynomial APIs are wrappers around signed/internal variants through `transmute`, reducing duplicate LLVM links while preserving public type names.

## State And Data Model

- Persistent state in this chunk is generator metadata, not mutable program state:
  - `arch_cfgs` and `auto_big_endian`.
  - YAML anchors for target/stability attributes.
  - Per-intrinsic fields: `name`, `doc`, `arguments`, `return_type`, `attr`, `assert_instr`, `static_defs`, `safety`, `big_endian_inverse`, `types`, and `compose`.
- Type rows are compact templates. Positional fields such as `{type[0]}`, `{neon_type[1]}`, `{neon_type[0].no}`, `{neon_type[1].lane}`, and `{neon_type[1].base_byte_size}` are resolved by the generator from type metadata.
- Const-generic state is expressed through `static_defs` and compile-time assertions. Lane and immediate indices are usually bounded by `static_assert_uimm_bits!`; some 64-bit single-lane forms require exact `N == 0`.
- Safety state is explicit:
  - Pure arithmetic, comparison, shuffle, conversion, and dot-product wrappers are marked `safe`.
  - Pointer loads/stores are marked unsafe with a `neon` reason and rely on caller validity/alignment requirements or generated unaligned accesses.
- Endianness state appears through global `auto_big_endian` and per-entry `big_endian_inverse`; lane operations and table-like shuffles are especially sensitive to this.

## Dependencies

- Generator dependencies:
  - The YAML schema and compose DSL implemented by `stdarch-gen-arm`.
  - Type metadata for `neon_type` and aliases such as `int8x8_t`, `uint32x4_t`, `poly64x2_t`, `float16x8_t`, and scalar `f16`.
  - Attribute rendering for Rust `cfg`, `cfg_attr`, `stable`, `unstable`, `target_feature`, `rustc_legacy_const_generics`, and test-only `assert_instr`.
- Rust/stdarch dependencies implied by generated code:
  - SIMD intrinsics/macros: `simd_and`, `simd_or`, `simd_xor`, `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_fma`, `simd_eq`, `simd_gt`, `simd_le`, `simd_select`, `simd_cast`, `simd_ctlz`, `simd_fabs`, `simd_shuffle!`, `simd_insert!`, and `simd_extract!`.
  - Helper intrinsics generated elsewhere in the same spec family, including `vdup*`, `vget*`, `vreinterpret*`, `vmull*`, `vqadd*`, `vqdmull*`, and load/store private wrappers.
  - Pointer helpers `crate::ptr::read_unaligned`, `core::ptr::write_unaligned`, and `crate::core_arch::macros::{interleaving_store!, deinterleaving_load!}`.
- LLVM intrinsic dependencies:
  - ARM links such as `llvm.arm.neon.vabds.*`, `vabdu`, `vcls`, `vld2*`, `vst*`, `vqdmull`, and dot-product forms.
  - AArch64/arm64ec links such as `llvm.aarch64.neon.sabd`, `uabd`, `fabd`, `cls`, `ld2/ld3/ld4`, `st1/st2/st3/st4`, `sdot/udot/usdot`, `fmin/fmax`, and `sqdmull/sqdmlal`.

## Risks And Edge Cases

- The spec is highly template-dense. A wrong positional type slot can silently generate incorrect public signatures, private LLVM wrapper signatures, or instruction assertions for every row in that intrinsic family.
- ARM and AArch64 links often have different argument order, pointer type, size argument, or intrinsic name. The load/store families are especially risky because some ARM entries pass an extra byte-size argument while AArch64 entries pass typed pointers.
- Many wrappers rely on `transmute` between signed, unsigned, polynomial, and vector-tuple aliases. Layout mismatches in type metadata would affect generated ABI and safety.
- Const-generic lane bounds must match hardware lane encoding. Off-by-one errors in `static_assert_uimm_bits!` values would either reject legal lanes or permit illegal immediates.
- `big_endian_inverse` and little-endian-only assertion predicates show that lane order is architecture-sensitive. Shuffle, `vext`, `vdup_lane`, and dot-product indexed forms need extra scrutiny on big-endian targets.
- Some entries assert `nop` for instruction checks because the generator uses scalar memory operations or wrappers rather than a direct instruction. These tests may miss regressions in actual instruction selection.
- FP16 and scalar `f16` entries mix stable vector FP16 gates with unstable scalar `f16` gates and `arm64ec` exclusions. Incorrect reuse of anchors could expose APIs on unsupported targets.
- Pointer load/store APIs are unsafe but many compose bodies use unaligned reads/writes or raw dereference-style stores. Generated docs and safety contracts outside this chunk must make aliasing, validity, and alignment requirements clear.
- The `vadd` polynomial entries intentionally implement XOR while documenting bitwise exclusive OR. This is semantically correct for polynomial vectors but easy to misread as normal addition.

## Unresolved Cross-Chunk References

- The chunk ends inside the `vqdmlsl{neon_type[1].noq}` intrinsic at line 7689. Its `types`, `compose`, and any scalar/lane variants continue in the next chunk.
- Many visible compose bodies call generated helpers whose definitions are outside this line range, including `vdup_n*`, `vdup_lane*`, `vget_lane*`, `vreinterpret*`, `vmull*`, `vqadd*`, `vqdmull*`, and private `_vld*`/`_vst*` LLVM wrappers.
- The YAML schema, type metadata, and code generator that interpret `FnCall`, `LLVMLink`, `Let`, `static_defs`, `assert_instr`, `big_endian_inverse`, and `{neon_type...}` placeholders are outside this source chunk.
- Later parts of `arm_shared.spec.yml` likely complete the remaining saturating multiply-subtract, narrowing, rounding, table, combine/get/move, and additional load/store families; whole-file conclusions should wait for those chunks.
