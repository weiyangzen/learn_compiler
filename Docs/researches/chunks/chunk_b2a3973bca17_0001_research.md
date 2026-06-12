# Chunk Research: chunk_b2a3973bca17_0001

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/aarch64.spec.yml`
Line range: 1-8133

## Scope

This chunk is the opening 8,133 lines of the AArch64 NEON YAML specification consumed by `stdarch-gen-arm`. It contains the top-level architecture configuration, shared YAML anchors for attributes and cfgs, and 411 visible intrinsic definition entries under `intrinsics:`. The chunk starts at the file header and ends in the middle of the `vqshrun_high_n_{neon_type[1]}` definition; the remainder of that intrinsic and all later AArch64 NEON definitions are outside this range.

The visible intrinsic families cover:

- Basic scalar/vector arithmetic and comparison: `vaddd`, `vabd`, `vceq`, `vtst`, `vabs`, `vcgt`, `vclt`, `vcle`, `vcge`, zero compares, absolute compares, `vsub`, `vdiv`, `vmul`, and `vfma`.
- Conversion and rounding: many `vcvt*` fixed/floating conversion forms, `vcvta`, `vcvtn`, `vcvtm`, `vcvtp`, high/narrow/widen FP conversions, scalar `f16` conversions, and `vrnd*` rounding forms.
- Duplication, extraction, high-half, widening, narrowing, and pairwise/reduction operations: `vdup*`, `vext`, `vaddv`, `vaddlv`, `vsubw_high`, `vsubl_high`, `vmovl_high`, `vpadd`, `vpmax`, `vpmin`, `vmax*`, and `vmin*`.
- Load/store tuple intrinsics: visible AArch64-only `vld1`, `vld2`, `vld3`, `vld4`, `vldap1`, `vstl1`, `vst1`, `vst2`, `vst3`, and `vst4` variants, including lane and duplicate forms.
- Crypto/extension feature families: SHA3 `veor3` and `vbcax`, AES-gated polynomial multiply/load-store variants, FCMA `vcadd`/`vcmla` variants, RDM `vqrdmlah`/`vqrdmlsh`, and many FP16/f16-gated definitions.
- Saturating arithmetic through the chunk tail: `vqadd`, `vqsub`, `vuqadd`, `vsqadd` begins after the chunk, `vqneg`, `vqdmull*`, `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqmovn*`, `vqmovun*`, `vqrdmulh`, `vqrshl`, `vqrshrn`, `vqrshrun`, `vqshl`, `vqshrn`, and the start of `vqshrun_high_n_*`.

## APIs And Generated Surface

This file is declarative input, not runtime Rust code. Each `- name:` block describes one intrinsic template that the generator expands across the listed `types` rows and wildcard substitutions. The exported API surface is therefore the generated functions in `crates/core_arch/src/<arch>/neon/generated.rs`, with signatures derived from these fields:

- `name`, `arguments`, `return_type`, and optional `static_defs` define Rust function names, parameter lists, return types, and const generic parameters such as `const N: i32` or `const LANE: i32`.
- `types` rows drive per-type expansion through wildcards such as `{type[0]}`, `{neon_type[1].no}`, `{neon_type[0].lane_nox}`, `{neon_type[1].N}`, and other suffix forms.
- `attr`, top-level `assert_instr`, and per-test `cfg_attr(... assert_instr ...)` generate Rust attributes, stability attributes, target-feature gates, cfg gates, and assembly assertion tests.
- `safety: safe` marks most arithmetic/conversion/comparison intrinsics safe. Load/store intrinsics with raw pointers use `safety: unsafe: [neon]`.
- `compose` defines generated function bodies using generator expressions such as `LLVMLink`, `FnCall`, `MethodCall`, `Let`, `Identifier`, `transmute`, arithmetic strings, and macro calls.

The top-level `arch_cfgs` declares this as an `aarch64` spec with target feature `neon` and LLVM prefix `llvm.aarch64.neon`. Several explicit `links` also target `arch: aarch64,arm64ec`, so the generated `extern`/link names are shared for normal AArch64 and ARM64EC where allowed.

## Control Flow

The generated control flow is mostly straight-line intrinsic wrappers:

1. The generator reads the global config and anchors.
2. For each intrinsic entry, it expands the Cartesian product of the `types` rows and any const-generic or wildcard-dependent suffixes.
3. It emits attributes from `attr` and instruction tests from `assert_instr` or `cfg_attr(... assert_instr ...)`.
4. It emits a body by evaluating the `compose` expression list in order. Earlier `LLVMLink` expressions create a private LLVM binding and set `{llvm_link}`; later `FnCall`s can call the generated binding or another generated intrinsic.
5. Const-generic lane/immediate variants usually begin with `static_assert!` or `static_assert_uimm_bits!`, then call a lower-level vector intrinsic, LLVM intrinsic, or a helper such as `vget*`, `vdup*`, `vcombine_*`, `vreinterpret*`, or `transmute`.

Several recurring body patterns are visible:

- Pure SIMD operations call Rust SIMD helpers such as `simd_eq`, `simd_ne`, `simd_gt`, `simd_le`, `simd_ge`, `simd_lt`, `simd_fabs`, `simd_cast`, `simd_trunc`, `simd_round`, `simd_floor`, `simd_ceil`, `simd_div`, `simd_add`, `simd_sub`, `simd_mul`, and `simd_fma`.
- Scalar AArch64 forms often duplicate inputs to vectors, call an existing vector intrinsic, then extract lane zero.
- Unsigned or polynomial variants frequently reuse signed implementations through `transmute` rather than linking a separate LLVM intrinsic.
- High-half operations use `vget_high_*`, then delegate to the non-high operation; high-narrow operations combine the existing low half with a newly narrowed high half via `vcombine_*`.
- Lane forms assert `LANE`, extract or duplicate a lane, and then call the scalar/vector base operation.
- Complex FCMA lane forms reinterpret FP vectors to integer lane groupings, duplicate lane pairs, reinterpret back, then call the base rotation-specific `vcmla`.
- Tuple load/store forms either call AArch64 LLVM lane/tuple intrinsics or use `read_unaligned`, `write_unaligned`, `deinterleaving_load!`, and `interleaving_store!` macros when the ABI shape does not map directly to one LLVM intrinsic.

There is no dynamic branching in this YAML chunk except through generator-time wildcard matching, target cfg attributes, static assertions, and type-row expansion.

## State And Configuration

The persistent state in this chunk is declarative generator state:

- Global target state: `arch_cfgs`, `auto_big_endian: true`, and `auto_llvm_sign_conversion: false`.
- Attribute anchors:
  - Stability: `neon-stable`, `neon-stable-fp16`, `aarch64-crc-stable`, `aarch64-stable-jscvt`.
  - Unstable features: `neon-unstable-fcma`, `neon-unstable-f16`, `neon-unstable-feat-lut`, `neon-unstable-feat-lrcpc3`, `neon-unstable-fp8`.
  - Target-feature gates: `neon-aes`, `neon-i8mm`, `neon-fp16`, `enable-fhm`, `enable-fcma`.
  - Cfg/test helpers: `target-not-arm64ec`, `msvc-disabled`, `test-is-arm`, endian cfg anchors, and `cfg-target-has-atomic-64`.
- Per-intrinsic generator state: `types` rows, const generic definitions, `substitutions` where present, `big_endian_inverse`, explicit LLVM link names, instruction assertions, and safety metadata.

`auto_big_endian: true` means the generator may add big-endian shuffles where possible. Individual intrinsics can also opt into `big_endian_inverse: true`, visible in pairwise and complex operations where lane order matters. `auto_llvm_sign_conversion: false` makes explicit signed/unsigned handling in this spec important; many unsigned variants manually link to signed LLVM machine types or transmute around signed implementations.

## Dependencies

This chunk depends on the `stdarch-gen-arm` generator and its spec grammar:

- `src/input.rs` handles `types`, predicate/n-variant expansion, and input rows.
- `src/intrinsic.rs` defines signatures, constraints, `LLVMLink`, generated LLVM link attributes, const generics, and wildcard-driven signature building.
- `src/expression.rs`, `src/wildcards.rs`, `src/wildstring.rs`, `src/fn_suffix.rs`, `src/typekinds.rs`, and `src/big_endian.rs` interpret `compose`, wildcard suffixes, type representations, and big-endian rewrites.
- `src/assert_instr.rs` and test-generation code consume `assert_instr` metadata.

The generated Rust depends on:

- Rust core architecture intrinsic support, including NEON type aliases such as `int8x16_t`, `float64x2_t`, `poly64x2_t`, tuple types such as `float64x2x4_t`, and scalar aliases such as `p64`, `p128`, and `f16`.
- Core SIMD/compiler intrinsics and macros including `simd_*`, `simd_shuffle!`, `static_assert!`, `static_assert_uimm_bits!`, `crate::core_arch::macros::{interleaving_store!, deinterleaving_load!, even, odd}`, `crate::ptr::read_unaligned`, and `core::ptr::write_unaligned`.
- LLVM AArch64 intrinsic names such as `llvm.aarch64.neon.fabd.*`, `llvm.aarch64.crypto.eor3*`, `llvm.aarch64.neon.fmulx.*`, `llvm.aarch64.neon.pmull64`, `llvm.aarch64.neon.vcmla.rot*.*`, `llvm.aarch64.neon.sqrdmlah.*`, and many saturating shift/narrowing links.
- Rust feature and target gates emitted from attributes: `neon_intrinsics`, `stdarch_neon_fp16`, `stdarch_neon_sha3`, `stdarch_neon_fcma`, `stdarch_neon_f16`, `rdm_intrinsics`, `neon`, `aes`, `sha3`, `fp16`, `fcma`, `rdm`, and `not(target_arch = "arm64ec")` for unsupported ARM64EC FP16/f16 cases.

## Risks And Edge Cases

- The chunk ends mid-definition at line 8133. Any analysis of the final visible `vqshrun_high_n_{neon_type[1]}` entry is incomplete without the next chunk.
- This spec relies heavily on wildcard expansion. A typo in a wildcard suffix, type-row index, or type-row arity can silently affect many generated variants or fail the generator far away from the visible YAML line.
- Const generic immediate and lane constraints are split between `static_defs`, generated `rustc_legacy_const_generics`, and body-level `static_assert!` calls. Missing or incorrect assertions would produce invalid lane/immediate wrappers or mismatched instruction tests.
- Several entries use explicit LLVM links with machine-type names. These are sensitive to LLVM intrinsic naming and signature changes, especially for scalar forms, unsigned wrappers using signed link signatures, and ARM64EC link sharing.
- `auto_llvm_sign_conversion: false` increases the burden on the spec to transmute or link unsigned variants correctly. Incorrect manual signed/unsigned handling could compile while producing the wrong ABI or instruction selection.
- Many FP16/f16 entries are gated with `target-not-arm64ec`; missing this gate on a related entry could expose an intrinsic on ARM64EC where the implementation is intentionally unsupported.
- Load/store intrinsics are unsafe pointer APIs. The spec marks them unsafe, but correctness depends on the generated safety docs and on helper macros preserving alignment, lane order, tuple layout, and endianness behavior.
- Some assertions are conditional on test and little-endian cfgs. Big-endian generation is enabled globally, but instruction assertions for high-half or lane forms are often only checked under little-endian tests, so BE-specific regressions may have weaker coverage.
- Several scalar wrappers depend on vector duplicate/extract semantics and `transmute` around scalar/vector types. These are compact but fragile if NEON type aliases, tuple layouts, or f16 representation rules change.
- Stability metadata is mixed across stable, newly stable FP16, unstable f16, unstable FCMA, and RDM stable entries. Feature attribute drift can accidentally expose unstable APIs or hide stable ones.
- `doc` strings are reused and sometimes imprecise, for example some min/max/pairwise entries still say "Floating-point add pairwise". This affects generated documentation quality even when code generation is correct.

## Unresolved Cross-Chunk References

- The `vqshrun_high_n_{neon_type[1]}` intrinsic starts at line 8127 and continues after line 8133. Its `static_defs`, `safety`, `types`, and `compose` body are outside this chunk.
- The rest of `aarch64.spec.yml` after line 8133 contains additional NEON families and may define later entries that visible definitions call by name.
- Many visible wrappers delegate to generated intrinsics from other parts of this same file or shared NEON specs, such as `vqadd_*`, `vqsub*`, `vmull_*`, `vld*`, `vst*`, `vdup*`, `vget*`, `vcombine_*`, `vreinterpret*`, `vqshrn_n_*`, and `vqrshrn_n_*`.
- The shared ARM NEON spec files and generator output path determine whether a called helper is generated locally, imported, or defined in another architecture-specific module.
- The exact generated Rust, tests, and LLVM extern blocks are produced by `stdarch-gen-arm`; they are not present in this YAML chunk and must be inspected in generated output or generator code for final behavior.
