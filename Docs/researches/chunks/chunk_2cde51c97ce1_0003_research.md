# Chunk Research: chunk_2cde51c97ce1_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 11249-16146

## Scope And Role

This chunk is a generated Rust `core_arch` SVE intrinsic slice. It starts in the middle of the tuple-extraction family, at `svget3_s64`, continues through tuple extraction, vector index construction, scalar insertion, last-active-lane extraction, and then covers a large block of unsafe SVE load wrappers. The range ends at the start of the two-vector tuple load family, after the body of `svld2_s8` and immediately before the documentation for `svld2_s16`.

Every public item is gated with `#[target_feature(enable = "sve")]` and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most wrappers are also `#[inline]`; instruction-test mappings use `#[cfg_attr(test, assert_instr(...))]`.

## APIs Covered

Non-memory APIs:

- `svget3_*` and `svget4_*` extract one vector from 3-vector or 4-vector tuple types using a const `IMM_INDEX` and `crate::intrinsics::simd::scalable::sve_tuple_get`. `static_assert_range!` constrains indexes to `0..=2` for `svget3_*` and `0..=3` for `svget4_*`.
- `svindex_s{8,16,32,64}` create linear series via LLVM SVE `index` intrinsics. The unsigned `svindex_u*` wrappers forward through the signed form and reinterpret with `.as_unsigned()`.
- `svinsr_n_{f32,f64,s8,s16,s32,s64}` insert a scalar into a shifted vector via LLVM SVE `insr` intrinsics. Unsigned `svinsr_n_u*` wrappers reinterpret operands through signed wrappers.
- `svlasta_*` and `svlastb_*` extract active-lane scalar values under a predicate. Floating and integer signed forms bind to LLVM `lasta`/`lastb`; unsigned forms reuse signed wrappers and reinterpret the scalar result with `.as_unsigned()`.

Memory-load APIs:

- `svld1_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` are basic predicated loads. Unsigned integer loads forward through signed integer loads.
- `svld1_gather_*` unextended gather loads cover signed/unsigned 32-bit and 64-bit vector indices, byte offsets, vector-of-address bases (`u32base`, `u64base`), scalar offsets, and scalar indexes. Floating and signed integer variants call LLVM directly where needed; unsigned variants generally reuse signed forms.
- `svld1_vnum_*` loads from `base.offset(svcnt*() * vnum)` for one vector-length-scaled block past `base`.
- `svld1ro_*` and `svld1rq_*` load and replicate a 1-element or quadword pattern across the scalable vector. Unsigned integer variants again forward through signed loads.
- Sign-extending loads use `svld1sb_*`, `svld1sh_*`, and `svld1sw_*` families for normal, `vnum`, gather offset/index, and vector-base gather forms. They return wider signed or unsigned SVE vectors after sign extension.
- Zero-extending loads use `svld1ub_*`, `svld1uh_*`, and `svld1uw_*` families for normal, `vnum`, gather offset/index, and vector-base gather forms. They return wider signed or unsigned SVE vectors after zero extension.
- `svld2_f32`, `svld2_f64`, and `svld2_s8` begin the two-vector tuple load family using LLVM `ld2.sret` intrinsics. The rest of `svld2_*` is outside this chunk.

## Control Flow

The control flow is intentionally shallow and wrapper-like:

1. Public functions normalize Rust-facing types into the type expected by LLVM intrinsics.
2. Direct wrappers declare a local `unsafe extern "unadjusted"` intrinsic with an `aarch64` `link_name`.
3. Predicates are converted from public `svbool_t` to lane-width predicates such as `svbool2_t`, `svbool4_t`, or `svbool8_t` by `pg.sve_into()` where the LLVM intrinsic requires element-width-specific predicates.
4. Signed/unsigned aliases forward to a canonical implementation and reinterpret with `.as_signed()` / `.as_unsigned()`.
5. Widening loads often receive a narrow LLVM vector such as `nxv4i8`, `nxv4i16`, `nxv2i8`, or `nxv2i32`, then widen through `crate::intrinsics::simd::simd_cast`.
6. Index-form vector-base gathers convert element indexes to byte offsets with `index.unchecked_shl(0|1|2|3)` depending on element width.
7. `vnum` wrappers compute an adjusted pointer with `base.offset(svcntb/svcnth/svcntw/svcntd() as isize * vnum as isize)` and delegate to the corresponding non-`vnum` load.

There are no loops, branches, allocation paths, or persistent state machines in this chunk.

## State And Data Effects

Most non-load wrappers are pure value transformations over SVE registers and predicates, but they may lower to target-specific CPU instructions. The load functions are `unsafe` because they dereference memory for each active predicate lane.

For pointer-based loads, caller-visible state effects are memory reads from the calculated active-lane addresses. Inactive predicate lanes are governed by the hardware intrinsic semantics rather than explicit Rust branching. Gather APIs multiply risk because each lane can address different memory.

Vector-base gather APIs take address bits in `svuint32_t` or `svuint64_t` lanes. Their documentation notes that these addresses lack Rust pointer provenance and are similar to recreating pointers from exposed integer addresses. This is a stronger aliasing/provenance caveat than ordinary `*const T` base plus offset APIs.

The `vnum` families depend on the current SVE vector length, which is not compile-time fixed. Address displacement therefore varies with runtime vector length and the element count function used by each wrapper.

## Dependencies

- Public SVE vector, predicate, and tuple types such as `svint32_t`, `svuint64_t`, `svfloat32_t`, `svbool_t`, `svfloat32x2_t`, `svint64x4_t`, and internal `nxv*i*` vector types are defined elsewhere in the same AArch64 SVE module.
- `crate::intrinsics::simd::scalable::sve_tuple_get` implements tuple lane extraction for `svget3_*` and `svget4_*`.
- `crate::intrinsics::simd::simd_cast` performs vector widening and reinterpretation for sign- and zero-extending loads.
- Conversion helpers `.as_signed()`, `.as_unsigned()`, and `.sve_into()` are required throughout this chunk.
- `static_assert_range!` enforces const immediate ranges for tuple extraction.
- `svcntb`, `svcnth`, `svcntw`, and `svcntd` are external SVE count helpers used by `vnum` pointer arithmetic.
- The backend contract depends on LLVM AArch64 SVE intrinsic names including `llvm.aarch64.sve.index.*`, `insr.*`, `lasta.*`, `lastb.*`, `ld1.*`, `ld1ro.*`, `ld1rq.*`, gather variants, scalar-offset gather variants, and `ld2.sret.*`.
- Test-only `assert_instr` names encode expected instruction mnemonics such as `index`, `insr`, `lasta`, `lastb`, `ld1b`, `ld1h`, `ld1w`, `ld1d`, `ld1sb`, `ld1sh`, `ld1sw`, `ld1rob`, `ld1roh`, `ld1row`, `ld1rod`, `ld1rqb`, `ld1rqh`, `ld1rqw`, `ld1rqd`, `ld2w`, `ld2d`, and `ld2b`.

## Risks And Invariants

- The function-to-LLVM-name mapping is the critical invariant. A wrong `nxv` suffix, predicate width, signed/unsigned extension mode, or gather addressing mode would compile but lower to the wrong instruction semantics.
- `svget3_*` and `svget4_*` rely on compile-time range checks. Removing or weakening `static_assert_range!` would allow invalid tuple extraction immediates.
- Unsigned wrappers often call signed wrappers and reinterpret bits. This is correct for many SVE integer operations but makes type-conversion correctness dependent on the canonical signed implementation.
- Zero-extending loads use a two-step pattern: call an intrinsic returning a signed narrow vector, reinterpret the narrow result as unsigned, then `simd_cast` to the wider unsigned vector. Sign-extending loads instead cast from the signed narrow vector. Reversing this order would change extension semantics.
- `index.unchecked_shl(...)` assumes fixed, small shifts derived from element size. It still pushes overflow and invalid-shift reasoning into generated-code invariants, especially for large signed `index` values.
- `base.offset(...)` in `vnum` wrappers inherits Rust pointer-offset requirements and additionally multiplies `vnum` by a runtime SVE vector element count. Overflows in the `isize` multiplication or out-of-object offsets are caller safety obligations.
- Gather load docs state `pointer::offset` constraints per active lane; users must supply valid addresses for every active predicate bit, not merely for the first lane.
- Vector-base gather APIs expose a provenance risk: lane address integers are not ordinary Rust pointers, so validity and aliasing guarantees cannot be checked by the type system.
- The chunk is generated and highly repetitive. Mechanical consistency is more important than local refactoring; hand edits could easily break only one type-width specialization.

## Unresolved Cross-Chunk References

- Lines before 11249 contain the start of `svget3_*`, including the `f32`, `f64`, `s8`, `s16`, and `s32` variants. This chunk begins mid-family at `svget3_s64`.
- The definitions of SVE public types, internal `nxv*` types, conversion traits, `static_assert_range!`, and count helpers are outside this range.
- The `svld2_*` family continues after line 16146 with at least `svld2_s16`, `svld2_s32`, `svld2_s64`, unsigned variants, and likely `vnum` tuple-load variants.
- Store, arithmetic, predicate-construction, and additional tuple APIs using the same generated conventions appear in other chunks of `generated.rs`.
- Safety documentation refers to `pointer::offset` and `core::ptr::with_exposed_provenance`; the deeper Rust memory-model contract is outside this generated wrapper chunk.
