# Chunk Research: chunk_42ea10ca768d_0001

Source path: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 1-7036

## Scope and Role

This chunk is the opening portion of the Rust `core_arch` MIPS SIMD Architecture module. It defines the public vector lane types, imports the MSA immediate-constification macro module, declares a large `extern "C"` surface mapped to LLVM `llvm.mips.*` intrinsics, and implements public Rust wrappers from `__msa_add_a_b` through `__msa_msubr_q_w`.

The module is included by `src/mips/mod.rs` only when `target_feature = "fp64"` is enabled, then re-exported as part of `core_arch::mips::*`. Every public wrapper in this chunk is `unsafe`, `#[inline]`, and `#[target_feature(enable = "msa")]`, so callers must satisfy MSA CPU-feature and intrinsic preconditions.

## Public Types

Lines 16-67 use the crate-level `types!` macro to define 128-bit MIPS vector types:

- Signed integer vectors: `v16i8`, `v8i16`, `v4i32`, `v2i64`.
- Unsigned integer vectors: `v16u8`, `v8u16`, `v4u32`, `v2u64`.
- Floating vectors: `v4f32`, `v2f64`.

These types are the API boundary for nearly every wrapper in the chunk. The implementations frequently pass them directly to LLVM intrinsics or use `crate::mem::transmute` to reinterpret an operand as the ABI type expected by a specific LLVM intrinsic.

## Extern Intrinsic Surface

Lines 70-1140 declare `extern "C"` functions with `#[link_name = "llvm.mips..."]`. These are not user-facing APIs but are the direct backend dependency for the wrappers. The declarations cover the complete MSA intrinsic set for the whole source file, not only the wrappers present in this chunk. As a result, many extern declarations in this chunk are consumed by later chunks.

Extern groups visible here include:

- Integer arithmetic and saturation: add, subtract, average, absolute sum, multiply-add/subtract, max/min, divide, modulo.
- Bit operations: logical `and/or/nor/xor`, immediate logical ops, bit clear/set/negate/insert/select, branch-test masks.
- Comparisons: integer signed/unsigned comparisons, immediate comparisons, and floating-point quiet/signaling/unordered comparisons.
- Control register access: `cfcmsa` and `ctcmsa`.
- Floating point: add, subtract, multiply, divide, sqrt, reciprocal, reciprocal sqrt, min/max, class, conversion, rounding/truncation, fixed-point conversion, and exponent scaling.
- Data movement: interleave, pack, splat, insert, copy, load/store, shuffle, shift, population count, leading sign/zero count.

The extern block is marked `#[allow(improper_ctypes)]` because Rust vector wrapper types are passed over an FFI-like boundary to compiler intrinsics.

## Public Wrapper APIs in This Chunk

The public functions implemented in lines 1143-7036 are thin wrappers around the extern declarations. They generally preserve the MSA instruction naming convention as Rust names prefixed with `__msa_`.

The implemented API families in this chunk are:

- `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`, `addvi`: absolute, saturated, vector, and immediate addition.
- `and_v`, `andi_b`: vector and immediate bitwise AND.
- `asub_s`, `asub_u`: absolute difference.
- `ave_s`, `ave_u`, `aver_s`, `aver_u`: signed/unsigned average and rounded average.
- `bclr`, `bclri`, `bset`, `bseti`, `bneg`, `bnegi`: bit clear/set/negate by vector or immediate bit index.
- `binsl`, `binsli`, `binsr`, `binsri`: bit insert left/right by vector or immediate index.
- `bmnz`, `bmnzi`, `bmz`, `bmzi`, `bsel`, `bseli`: bit mask merge/select operations.
- `bnz_*`, `bz_*`: branch-test style predicates returning `i32` masks or condition values.
- `ceq`, `ceqi`, `cle_s/u`, `clei_s/u`, `clt_s/u`, `clti_s/u`: vector and immediate compare operations. Unsigned compare wrappers intentionally return signed mask vectors such as `v16i8`, `v8i16`, `v4i32`, and `v2i64`.
- `cfcmsa`, `ctcmsa`: copy from/to MSA control registers.
- `copy_s`, `copy_u`: copy selected vector elements into a general-purpose scalar result with sign or zero extension.
- `div_s`, `div_u`, `mod_s`, `mod_u`: vector integer division and modulo.
- `dotp_s/u`, `dpadd_s/u`, `dpsub_s/u`: dot-product, dot-product add, and dot-product subtract.
- Floating-point operations from `fadd` through `ftrunc_u`: arithmetic, comparisons, classification, conversion, fixed-point conversion, min/max, reciprocal/sqrt, rounding, truncation, and unordered/signaling predicates.
- `hadd_s/u`, `hsub_s/u`: horizontal add/subtract widening operations.
- `ilvev`, `ilvl`, `ilvod`, `ilvr`: interleave even/left/odd/right element groups.
- `insert`, `insve`: insert scalar or vector-selected element into a vector.
- `ld_*`, `ldi_*`: vector load and immediate load.
- `madd_q`, `maddr_q`, `maddv`: fixed-point and integer multiply-add variants.
- `max_a`, `max_s/u`, `maxi_s/u`, `min_a`, `min_s/u`, `mini_s/u`: absolute, signed, unsigned, and immediate max/min.
- `move_v`: vector move.
- `msub_q`, `msubr_q`: fixed-point multiply-subtract and rounded multiply-subtract. The chunk ends immediately after `__msa_msubr_q_w`; subsequent multiply-subtract vector wrappers continue in the next chunk.

## Control Flow and Implementation Pattern

There is almost no algorithmic control flow in this chunk. Each wrapper maps one Rust API call to one LLVM intrinsic call:

1. The wrapper takes vector, scalar, pointer, or immediate operands.
2. If the target MSA instruction requires an immediate operand, the wrapper declares a tiny local `macro_rules! call` adapter.
3. The wrapper dispatches through one of the `constify_*` macros imported from `mips/msa/macros.rs`.
4. Otherwise, it directly calls the corresponding `msa_*` extern function.
5. Many second operands are passed as `mem::transmute(...)` before the extern call. This is used to satisfy LLVM intrinsic ABI typing while exposing a more natural Rust type at the public wrapper boundary.

The immediate wrappers use `#[rustc_args_required_const(N)]`, where `N` is the zero-based argument index that must be a compile-time constant. Examples in this chunk include `addvi_*`, `bclri_*`, `ceqi_*`, `copy_*`, `ld_*`, `ldi_*`, `maxi_*`, and `mini_*`.

The immediate constification macros are external to this source file but visible as a dependency at `src/mips/msa/macros.rs`. Those macros expand a masked immediate value into a match arm that invokes the local `call` macro with a literal immediate. The macro families used by this chunk include `constify_imm_s13`, `constify_imm_s12`, `constify_imm_s11`, `constify_imm_s10`, `constify_imm6`, `constify_imm5`, `constify_imm_s5`, `constify_imm4`, `constify_imm3`, `constify_imm2`, and `constify_imm1`.

## State and Side Effects

Most wrappers are pure register-to-register intrinsic calls from Rust's perspective, but several have externally observable effects or architecture-state coupling:

- `__msa_cfcmsa` reads an MSA control register selected by an immediate.
- `__msa_ctcmsa` writes an MSA control register selected by an immediate.
- `__msa_ld_b`, `__msa_ld_h`, `__msa_ld_w`, and `__msa_ld_d` read memory from a raw `*mut u8` base plus an immediate offset.
- Division and modulo wrappers document MSA-level unpredictable results when divisor elements are zero.
- Floating-point wrappers depend on the target's MSA floating-point behavior, including NaN, unordered, quiet/signaling comparison, rounding, and exception semantics.

No Rust-owned mutable module state is defined in this chunk.

## Dependencies

Internal dependencies:

- `crate::mem` for `mem::transmute` in many wrappers.
- `types!` macro from the surrounding `core_arch` infrastructure.
- `mips/msa/macros.rs` for immediate constification macro expansion.
- `stdarch_test::assert_instr` under `#[cfg(test)]` for instruction selection tests.

Compiler/backend dependencies:

- LLVM MIPS intrinsic symbols such as `llvm.mips.add.a.b`, `llvm.mips.fadd.w`, `llvm.mips.ld.d`, and many others.
- Rust `#[target_feature(enable = "msa")]` code generation.
- Rust internal `#[rustc_args_required_const]` attributes for immediate operands.

Architecture/configuration dependency:

- The parent MIPS module compiles and re-exports this MSA module only under `#[cfg(target_feature = "fp64")]`, with a comment noting that non-`fp64` builds fail in LLVM even if unused.

## Risks and Edge Cases

- The wrappers are `unsafe` and assume the caller runs them only when MSA is available. Calling across an unsupported CPU or compilation target can be undefined or fail to codegen.
- Raw memory loads use `*mut u8` and immediate offsets; alignment, address validity, and architectural load semantics are caller responsibilities.
- `mem::transmute` is used extensively for same-width vector reinterpretation. This is compact but brittle if vector type layout, lane type, or extern signatures drift.
- Immediate macros mask inputs before dispatch. This matches common intrinsic lowering constraints but can silently wrap an out-of-range immediate rather than rejecting it at runtime; the API relies on compile-time constant requirements and architecture semantics.
- The `constify_imm_s13` macro in the dependency file has an apparent anomalous arm around the positive offset sequence (`3700 => $expand!(3700)`) amid otherwise 8-byte-aligned offsets. This chunk uses that macro for `ld.d`, so the merged file review should verify whether this is intentional, unreachable due to masking/alignment, or a typo.
- Some `cfg_attr(test, assert_instr(...))` metadata appears inconsistent with function parameter names in visible wrappers, for example `sat_*` assertions are in later code but externs are in this chunk; cross-chunk validation should confirm instruction-test metadata for all immediate widths.
- Several 16-bit floating-point intrinsics are present only as commented-out `FIXME` sections. The wrappers that would use `f16x8` are block-commented in this chunk, and the extern declarations for those symbols are also commented. Any merged report should avoid treating `f16x8` as an active public type in this file.
- Control-register wrappers are documented as not testable in user mode. Their `assert_instr` attributes may compile-check instruction selection, but behavior validation requires privileged or architecture-specific handling.
- Division and modulo operations explicitly document unpredictable results on zero divisors; callers must guard inputs if deterministic behavior matters.

## Unresolved Cross-Chunk References

- The extern block declares many functions whose wrappers occur after line 7036, including `msubv`, `mul_q`, `mulr_q`, `mulv`, `nloc`, `nlzc`, logical `nor/or`, packing, population count, saturation, shifts, splats, stores, subtraction, shuffle, and XOR families.
- This chunk ends after `__msa_msubr_q_w`; the next wrapper group beginning with vector multiply-subtract is outside the requested range.
- Test coverage for this module starts much later in the file, outside this chunk. The active wrappers here include `#[cfg_attr(test, assert_instr(...))]`, but the actual test module and test vectors are cross-chunk references.
- The detailed definitions of the `types!` macro are outside this file. The merged report should connect these MSA vector newtypes to the shared `core_arch` SIMD type generation machinery.
- The parent module gating in `src/mips/mod.rs` is outside this source file but directly controls whether this module is available to users.
