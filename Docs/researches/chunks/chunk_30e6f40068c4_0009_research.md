# Chunk Research: chunk_30e6f40068c4_0009

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 40228-44957

## Scope And Role

This chunk is the final segment of the generated AArch64 SVE intrinsic wrapper file. It begins inside the documentation block for `svst3_vnum_u64`, then completes the remaining generated wrappers through the file end at `svzip2q_u64`.

The code is almost entirely public Rust API surface for unstable `stdarch_aarch64_sve` intrinsics. Each wrapper is annotated with `#[inline]`, `#[target_feature(enable = "...")]`, `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`, and often `#[cfg_attr(test, assert_instr(...))]`. Most wrappers bind a local `unsafe extern "unadjusted"` declaration to an LLVM SVE intrinsic using `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, then call it inside a small safe or unsafe Rust facade.

## APIs Covered

Store APIs:

- `svst3_vnum_u64` closes the preceding three-vector store family by scaling `vnum` with `svcntd()` and delegating to `svst3_u64`.
- `svst4_{f32,f64,s8,s16,s32,s64}` store four-vector tuple data to memory using LLVM `st4` intrinsics. The wrappers extract tuple lanes with `svget4_*::<0..3>`.
- `svst4_{u8,u16,u32,u64}` delegate to signed store wrappers using `base.as_signed()` and `data.as_signed()`.
- `svst4_vnum_*` variants compute `base.offset(svcnt{b,h,w,d}() as isize * vnum as isize)` before delegating to the non-`vnum` store.
- `svstnt1_{f32,f64,s8,s16,s32,s64}` provide non-temporal single-vector stores via LLVM `stnt1` intrinsics.
- `svstnt1_{u8,u16,u32,u64}` delegate through signed equivalents.
- `svstnt1_vnum_*` variants add vector-length-scaled pointer offsets before calling the base non-temporal store.

Arithmetic APIs:

- `svsub_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}_{m,x,z}` and `_n_` scalar forms implement predicated subtract. Float and signed integer `_m` wrappers call LLVM `fsub` or `sub`. `_n_` variants duplicate scalars with `svdup_n_*`. `_x` variants delegate to `_m`. `_z` variants zero inactive `op1` lanes via `svsel_*`.
- Unsigned `svsub_u*` wrappers reinterpret through signed vectors with `.as_signed()` and `.as_unsigned()`.
- `svsubr_*` mirrors `svsub_*` for reversed subtraction, using LLVM `fsubr`/`subr` or signed delegation for unsigned forms.

I8MM dot/matrix APIs:

- `svsudot_lane_s32<const IMM_INDEX: i32>` implements signed-by-unsigned dot product lane form, guarded by `static_assert_range!(IMM_INDEX, 0..=3)`, with `target_feature(enable = "sve,i8mm")`.
- `svsudot_s32` swaps operands and delegates to `svusdot_s32`; `svsudot_n_s32` duplicates a scalar `u8`.
- `svusdot_lane_s32`, `svusdot_s32`, and `svusdot_n_s32` implement unsigned-by-signed dot products with `i8mm`.
- `svusmmla_s32` wraps unsigned-by-signed matrix multiply-accumulate.

Table and trigonometric helper APIs:

- `svtbl_{f32,f64,s8,s16,s32,s64}` wrap single-vector table lookup through LLVM `tbl`; unsigned variants delegate through signed forms.
- `svtmad_{f32,f64}<const IMM3: i32>` wrap trigonometric multiply-add coefficient intrinsics with `static_assert_range!(IMM3, 0..=7)`.
- `svtsmul_{f32,f64}` and `svtssel_{f32,f64}` wrap trigonometric starting/select coefficient intrinsics and reinterpret unsigned index/control vectors as signed values for LLVM.

Permutation APIs:

- `svtrn1_*` and `svtrn2_*` interleave even or odd elements for predicate, float, signed integer, and unsigned integer vectors.
- `svtrn1q_*` and `svtrn2q_*` perform quadword interleave forms and require `target_feature(enable = "sve,f64mm")`.
- `svuzp1_*`/`svuzp2_*` concatenate even/odd elements, with `q` variants requiring `sve,f64mm`.
- `svzip1_*`/`svzip2_*` interleave low/high halves, with `q` variants requiring `sve,f64mm`.
- Predicate-width variants such as `_b16`, `_b32`, and `_b64` call narrower `svbool{8,4,2}_t` LLVM intrinsics and convert with `.sve_into()`.

Predicate and state APIs:

- `svwhilele_b{8,16,32,64}_{s32,s64,u32,u64}` and `svwhilelt_b{8,16,32,64}_{s32,s64,u32,u64}` create loop predicates. Signed forms bind `whilele`/`whilelt`; unsigned forms bind `whilels`/`whilelo` and reinterpret scalars with `.as_signed()`.
- `svwrffr` writes a predicate to the SVE first-fault register through LLVM `wrffr`.

Undef APIs:

- `svundef_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` and tuple forms `svundef2_*`, `svundef3_*`, `svundef4_*` are unsafe APIs documented as creating uninitialized values. In this generated Rust implementation they return zero-filled values via `svdup_n_*` and `svcreate{2,3,4}_*`, preserving the API shape while avoiding direct uninitialized construction in the wrapper body.

## Control Flow

Control flow is intentionally shallow and generated:

- Direct LLVM wrappers define a local extern function and immediately call it.
- Delegating wrappers normalize unsigned types to signed storage/arithmetic/permutation forms with `.as_signed()`/`.as_unsigned()`.
- Scalar `_n_` forms call vector forms after `svdup_n_*`.
- `_x` predicated arithmetic forms are aliases of `_m` in this chunk.
- `_z` predicated arithmetic forms select zero for inactive `op1` lanes before calling `_m`.
- `vnum` store forms compute a vector-length-scaled pointer offset and then call the corresponding non-`vnum` store.
- Immediate-operand forms perform compile-time range validation with `static_assert_range!` before passing the const value to LLVM.

There are no loops or branches in the Rust code itself. Dynamic behavior is delegated to SVE instructions selected by LLVM intrinsics and controlled by predicates, immediate constants, and target features.

## State And Side Effects

The main stateful side effects are memory and architectural state:

- Store wrappers write to memory at `base` or at a vector-length-scaled offset from `base`, for lanes active under `pg`.
- Non-temporal stores have explicitly documented memory-ordering caveats and may require barriers in caller code.
- `svwrffr` mutates the architectural first-fault register.
- `svwhile*` functions produce predicate masks but do not mutate Rust-visible state.
- Arithmetic, table, trigonometric, undef, and permutation wrappers return vector values without Rust-visible side effects, aside from executing target-specific instructions.

Unsafe boundaries are concentrated around pointer-based stores, uninitialized-value APIs, and calls to LLVM intrinsics. Some public wrappers are safe even though they use internal unsafe extern calls; safety is justified by the intrinsic being a pure vector operation or a state operation without Rust memory safety preconditions.

## Dependencies

This chunk depends on definitions and helper APIs from earlier in the same module or sibling generated/type modules:

- SVE vector and predicate types: `svbool_t`, `svbool{2,4,8}_t`, `svfloat*_t`, `svint*_t`, `svuint*_t`, and tuple types such as `svuint64x3_t` and `svfloat32x4_t`.
- Tuple extraction/creation helpers: `svget4_*`, `svcreate2_*`, `svcreate3_*`, `svcreate4_*`.
- Scalar duplication and zero constructors: `svdup_n_*`.
- Predicate/data selection helpers: `svsel_*`.
- Vector-length counters: `svcntb`, `svcnth`, `svcntw`, `svcntd`.
- Conversion traits or inherent methods: `.sve_into()`, `.as_signed()`, `.as_unsigned()`.
- Compile-time immediate validation macro `static_assert_range!`.
- LLVM AArch64 SVE intrinsic symbols under `llvm.aarch64.sve.*`.
- Test-only `assert_instr` infrastructure for expected instruction mnemonics.

Target-feature dependencies are visible in attributes:

- Most APIs require `sve`.
- Dot/matrix i8 APIs require `sve,i8mm`.
- Quadword permutation forms require `sve,f64mm`.

## Risks And Invariants

- Pointer safety is caller-owned for all store APIs. `vnum` offset calculation multiplies a runtime vector length by a signed `i64`, casts to `isize`, and calls `pointer::offset`; callers must ensure resulting addresses are in bounds and aligned for all active lanes.
- Non-temporal store wrappers expose architectural memory-ordering behavior that Rust's type system does not encode; callers may need explicit barriers.
- Predicate conversions must match element width exactly. The generated use of `svbool_t` versus `svbool{8,4,2}_t` is a key invariant for correct LLVM intrinsic signatures.
- Unsigned wrappers reuse signed LLVM forms extensively. This is sound only for operations where bit-pattern reinterpretation has the same instruction semantics; generated names and `assert_instr` checks are important guardrails.
- Immediate APIs rely on `static_assert_range!`; incorrect ranges would compile to invalid instruction encodings.
- `svundef*` documentation says uninitialized, but implementations return zeros. This mismatch is likely intentional for Rust soundness/codegen compatibility, but cross-file consumers may expect only the documented semantic contract rather than zero initialization.
- Safe wrappers around `unsafe extern "unadjusted"` depend on correct LLVM intrinsic signatures and ABI assumptions. Signature drift in LLVM or type definitions would be high risk.
- This is generated code; manual edits risk breaking consistency across type families and instruction mnemonics.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `svst3_vnum_u64` documentation block; the beginning of the `svst3_vnum_*` family and `svst3_u64` are in the preceding chunk.
- Many helper functions used here are defined earlier in `generated.rs`, including `svdup_n_*`, `svsel_*`, `svcnt*`, `svget4_*`, `svcreate*`, and signed base wrappers that unsigned APIs delegate to.
- Type aliases/newtypes, conversion methods, target-feature gating conventions, and `static_assert_range!` are outside this line range.
- The generator that produced this file is not visible in this chunk; any systemic naming/signature decisions must be reconciled with generation logic elsewhere.
- This chunk ends at the physical end of `generated.rs`, so there are no forward references to later lines in this source file.
