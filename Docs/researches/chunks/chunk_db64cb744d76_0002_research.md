# Chunk Research: chunk_db64cb744d76_0002

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml`
Line range: 7690-14864

## Scope

This chunk is a middle slice of the ARM shared NEON intrinsic generator spec. It is YAML data consumed by `stdarch-gen-arm`, not executable Rust itself. Each top-level `- name:` entry describes one generated intrinsic family with templated names, argument lists, return types, feature/cfg/stability attributes, type rows, and `compose` recipes that lower the public intrinsic to other generated intrinsics, SIMD macros, direct LLVM intrinsics, pointer loads/stores, or inline Rust snippets.

The range starts inside the prior `vqdmlsl{neon_type[1].noq}` entry: line 7690 already belongs to its `attr`, `safety`, `types`, and `compose` fields. The first complete entry starts at line 7703. The range ends inside a second `Bitwise Select` entry for FP16 at line 14864, before its type rows and compose body are visible.

## APIs And Data Defined

The visible API surface is a large set of generated ARM/AArch64 NEON, crypto, CRC, and helper intrinsics. Important visible groups include:

- Saturating multiply, narrow, and shift families: `vqdmlsl*`, `vqdmulh*`, `vqmovn*`, `vqmovun*`, `vqrdmulh*`, `vqrshl*`, `vqrshrn_n*`, `vqrshrun_n*`, `vqshl*`, `vqshrn_n*`, `vqshrun_n*`, `vqshlu*`, and `vqabs*`.
- Floating reciprocal/reciprocal-square-root and compare/multiply families: `vrsqrts*`, `vrecpe*`, `vrecps*`, `vfms*`, `vmul*`, `vmls*`, `vmla*`, `vcge*`, `vcle*`, `vclt*`, `vcvt*`, and FP16 conversion/extraction/duplication helpers.
- Reinterpret and vector lane utilities: many `vreinterpret*` templates, `vcreate_*`, `vset_lane*`, `vget_low/high*`, `vget_lane*`, `vmov*`, and `vcombine*`.
- Shift and insert helpers: `vshl*`, `vshll_n_*`, `vshr*`, `vshrn_n_*`, `vsra*`, `vrsra*`, private `vshiftlins*`/`vshiftrins*`, public `vsri*`, and `vsli*`.
- Permutation and table operations: `vrev64*`, `vtrn*`, `vzip*`, `vuzp*`, `vtbx1`-`vtbx4`, `vtbl1`-`vtbl4`, with private signed `i8` kernels and public signed/unsigned/poly wrappers.
- Memory intrinsics: many unsafe `vst1*`, `vld1*`, `vld1_lane*`, `vld1_dup*`, `vld4*`, `vld4_dup*`, and `vld4_lane*` entries. These cover integer, unsigned, polynomial, `f32`, `f16`, tuple widths, lane loads, duplicate loads, and architecture-specific ARM versus AArch64 lowering.
- Crypto and checksum intrinsics: AES `vaeseq_u8`, `vaesdq_u8`, `vaesmcq_u8`, `vaesimcq_u8`; SHA1/SHA256 helpers `vsha1*` and `vsha256*`; CRC32/CRC32C helpers `__crc32*`.
- Pairwise/add/narrow/bitwise families near the end: `vabs*`, `vpmin*`, `vpmax*`, `vraddhn*`, `vraddhn_high*`, `vpadd*`, `vpadal*`, `vpaddl*`, `vcnt*`, `vmmla*`, `vusmmla*`, `vaba*`, `vadd*`, `vaddl*`, `vaddw*`, `vaddhn*`, `vmovn*`, `vmovl*`, `vmvn*`, `vbic*`, and the first visible `vbsl*` body.

The entries use generator template variables such as `{type[0]}`, `{neon_type.no}`, `{neon_type[1].dup_nox}`, and `{neon_type[0].N}` to expand one YAML stanza into many concrete Rust intrinsic functions.

## Control Flow

There is no runtime control flow in the YAML file itself. The generator-visible flow is declarative:

1. For each entry, the generator expands the `types` matrix into concrete intrinsic signatures.
2. It applies `attr`, `static_defs`, `visibility`, `safety`, `assert_instr`, and `big_endian_inverse` metadata to the emitted Rust item.
3. It lowers each `compose` list into a function body. The body can be a direct LLVM intrinsic binding, a call to another generated intrinsic, a SIMD macro call, a `Let`/`Const` sequence, an identifier/raw Rust snippet, or a transmute/cast wrapper.
4. Architecture gates select separate ARM and non-ARM/AArch64 definitions for the same public name where LLVM intrinsic signatures differ.

The generated runtime control flow is mostly straight-line expression evaluation. Examples visible in this chunk include:

- Saturating subtract-long forms compute a doubled widening multiply via `vqdmull*` and subtract it from the accumulator with `vqsub*`.
- Scalar multiply forms first duplicate scalar operands with `vdup*`, then call vector forms.
- Immediate shifts and lane operations validate const generics with `static_assert!` or `static_assert_uimm_bits!`, build vector splats of `N` or `-N`, then call the variable-shift helper or LLVM narrow-shift intrinsic.
- High-half forms extract high lanes with `vget_high_*`, cast or extend them, operate, then combine with a previous low half via `vcombine_*`.
- Bitwise select computes `(mask & b) | (!mask & c)` using `simd_and`, `simd_or`, `simd_xor`, and transmutes through integer vector types.
- Table lookup wrappers transmute unsigned/poly vectors into the signed private `vtbl*`/`vtbx*` kernels, then transmute results back.
- ARM-only 64-bit CRC entries split a `u64` into two `u32` halves and call the 32-bit LLVM CRC intrinsic twice.

## State And Data Effects

Most entries are `safety: safe` and only operate on vector/scalar values. They do not mutate global state. Their state effects are local register/value transformations in the generated intrinsic bodies.

Unsafe memory entries are the main side-effecting APIs:

- `vst1*` entries store one or more vector registers to raw pointers and require caller-side pointer validity/alignment expectations appropriate to the intrinsic.
- `vld1*`, `vld1_lane*`, `vld1_dup*`, `vld4*`, `vld4_dup*`, and `vld4_lane*` entries read through raw pointers. Lane-load variants combine loaded scalar memory with an existing source vector via `simd_insert!`; duplicate-load variants splat one loaded element to all lanes; tuple loads build structure-of-vectors results.
- Several load/store entries pass explicit alignment constants using `crate::mem::align_of::<T>()` or immediate size arguments to ARM LLVM intrinsics.

Const-generic state is enforced at compile time through generated `static_defs`, `rustc_legacy_const_generics`, and `static_assert*` calls. Lane and shift immediates are part of the API contract, not runtime values.

## Dependencies

This chunk depends heavily on generator-level anchors and helper constructs defined elsewhere in the same YAML file or generator:

- Attribute anchors: `*neon-v7`, `*enable-v7`, `*target-is-arm`, `*target-not-arm`, `*neon-stable`, `*neon-arm-unstable`, `*neon-cfg-arm-unstable`, `*neon-not-arm-stable`, `*neon-v8`, `*neon-aes`, `*neon-fp16`, `*arm-fp16`, `*neon-unstable-f16`, `*target-not-arm64ec`, `*aarch64-crc-stable`, `*arm-crc-unstable`, and target/test anchors such as `*test-is-arm`, `*not-arm`, `*neon-target-aarch64-arm64ec`, and `*all-neon-target-aarch64-arm64ec-little-endian`.
- Generator AST operations: `FnCall`, `LLVMLink`, `Let`, `Const`, `Identifier`, `visibility: private`, `static_defs`, `safety`, `assert_instr`, and `big_endian_inverse`.
- Rust/core-arch helpers emitted or imported by the generated code: `transmute`, `simd_add`, `simd_sub`, `simd_mul`, `simd_shl`, `simd_shr`, `simd_cast`, `simd_shuffle!`, `simd_insert!`, `simd_extract!`, `simd_and`, `simd_or`, `simd_xor`, `simd_le`, `simd_lt`, `simd_ge`, `simd_ctpop`, `static_assert!`, `static_assert_uimm_bits!`, `crate::mem::align_of`, and `crate::core_arch::macros::deinterleaving_load!`.
- Other intrinsic entries in this file: many compose recipes call generated functions such as `vqsub*`, `vqdmull*`, `vdup*`, `vget_high_*`, `vcombine_*`, `vabd*`, `vld1_*`, `vst1_*`, private `vtbl*`/`vtbx*`, and private `_v*` LLVM wrapper names.
- LLVM intrinsic names are architecture-specific and must match backend signatures. Visible examples include `llvm.arm.neon.*`, `llvm.aarch64.neon.*`, `llvm.aarch64.crypto.*`, `llvm.arm.neon.aes*`, `llvm.arm.neon.sha*`, `llvm.aarch64.crc32*`, and `llvm.arm.crc32*`.

## Risks And Invariants

- This is a generator contract. A small YAML shape change can alter many emitted public Rust intrinsics, their stability attributes, target features, safety, or instruction assertion tests.
- Duplicate public `name` templates are intentional when split by target architecture, type family, or feature. Merging or reordering them without respecting `cfg` gates can create duplicate Rust definitions or remove required ARM/AArch64 variants.
- Immediate ranges are semantic invariants. `static_assert_uimm_bits!` is used for bit-width immediates, while explicit range predicates are used where inclusive bounds differ. Changing a bound can emit invalid instructions or reject valid ACLE intrinsics.
- ARM and AArch64 LLVM links often have different argument order and immediate types. Load/store and narrow-shift entries are especially sensitive: ARM variants often pass pointer first plus size/alignment vectors; AArch64 variants may pass vector operands first and pointer last.
- `big_endian_inverse: true` marks entries whose generated lane order must be adjusted for big-endian targets. Removing it from reinterpret, combine, table, or crypto entries can silently change lane semantics.
- `assert_instr: [nop]` or `cfg_attr(... assert_instr [nop])` is often intentional for pure casts, shuffles, or wrappers that should compile away. Treating it as missing instruction coverage would be a false positive.
- Many unsigned/poly/FP wrappers use `transmute` to delegate to signed integer kernels. Type row compatibility and lane counts must remain exact or generated code can become UB-prone or fail to type-check.
- Unsafe memory entries expose raw pointer reads/writes. The YAML `safety: unsafe: [neon]` annotations are part of the public API safety surface and must not be dropped when refactoring compose forms.
- Some raw Rust snippets work around backend or inlining behavior, such as the ARM `vld1_p64` path and ARM 64-bit CRC split implementation. Replacing them with cleaner-looking calls may regress instruction selection.
- Commented-out type rows for `poly64` `vsri`/`vsli` say those live in another source file. Re-enabling them here could duplicate definitions.
- One visible SHA entry has `name: "vsha1su1q_u32"` but an `LLVMLink` name of `"vsha1su0q_u32"`. This may be intentional generator-local naming or a latent typo; it needs cross-checking against generated output before changing.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `vqdmlsl{neon_type[1].noq}`: this chunk only sees its trailing attributes, type rows, and composition at lines 7690-7701.
- The next chunk contains the rest of the FP16 `Bitwise Select` entry that begins at line 14857. Its type rows, compose implementation, and closing boundary are not visible here.
- Attribute anchor definitions, type alias metadata, and parser semantics for `FnCall`, `LLVMLink`, `Identifier`, `big_endian_inverse`, and `visibility` are outside this line range.
- Many helper intrinsics referenced by compose bodies are defined in earlier or later chunks of this same spec, including `vqdmull*`, `vdup*`, `vabd*`, `vcombine_*`, `vget_high_*`, private `_vld*`/`_vst*` wrappers, and some `core_arch/src/arm/neon.rs` poly64 shift-insert definitions mentioned by comments.
- Actual generated Rust output and tests are outside this chunk. Instruction assertion correctness, duplicate-name resolution, and stability/cfg behavior require checking the generator and emitted files, not only this YAML slice.
