# Chunk Research: chunk_ff2087b2ab96_0008

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`

Line range: 35074-40227

## Scope

This chunk covers a generated block of AArch64 SVE Rust intrinsics. It begins in the middle of the `svreinterpret_u32_*` family and ends in the middle of the `svst3_vnum_*` family. The exposed APIs are all `#[inline]`, gated by `#[target_feature(enable = "sve")]`, and marked `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most functions also carry `#[cfg_attr(test, assert_instr(...))]` assertions that bind them to the expected AArch64/SVE instruction mnemonic during codegen tests.

The chunk falls into these API groups:

- Reinterpret wrappers: `svreinterpret_u32_*` and `svreinterpret_u64_*`.
- Reverse and byte/halfword/word reverse wrappers: `svrev*`, `svrevb_*`, `svrevh_*`, `svrevw_*`.
- Floating-point rounding wrappers: `svrinta`, `svrinti`, `svrintm`, `svrintn`, `svrintp`, `svrintx`, and `svrintz`.
- Reciprocal square-root estimate/step wrappers: `svrsqrte_*` and `svrsqrts_*`.
- Floating-point scale wrappers: `svscale_*` and scalar-immediate `svscale_n_*`.
- Predicate select wrappers: `svsel_*`.
- Tuple mutation helpers: `svset2_*`, `svset3_*`, `svset4_*`.
- First-fault register side-effect operation: `svsetffr`.
- Splice and square-root wrappers: `svsplice_*`, `svsqrt_*`.
- Store operations: contiguous `svst1_*`, scatter `svst1_scatter_*`, narrow stores `svst1b/h/w_*`, vnum stores, two-vector tuple stores `svst2_*`, and the beginning of three-vector tuple stores `svst3_*` / `svst3_vnum_*`.

## APIs and Behavior

### Reinterpret APIs

Lines 35074-35200 continue the generated reinterpret matrix:

- `svreinterpret_u32_s32`, `svreinterpret_u32_s64`, `svreinterpret_u32_u8`, `svreinterpret_u32_u16`, `svreinterpret_u32_u32`, `svreinterpret_u32_u64`.
- `svreinterpret_u64_f32`, `svreinterpret_u64_f64`, `svreinterpret_u64_s8`, `svreinterpret_u64_s16`, `svreinterpret_u64_s32`, `svreinterpret_u64_s64`, `svreinterpret_u64_u8`, `svreinterpret_u64_u16`, `svreinterpret_u64_u32`, `svreinterpret_u64_u64`.

Each wrapper returns a differently typed SVE vector via `unsafe { crate::intrinsics::transmute_unchecked(op) }`. There is no runtime control flow or data conversion; the API only reinterprets the scalable vector bit pattern.

Cross-chunk note: the range starts after `svreinterpret_u32_f64`, `svreinterpret_u32_s8`, and `svreinterpret_u32_s16`; those preceding variants are outside this chunk.

### Reverse APIs

Lines 35209-35366 define:

- Predicate reverse wrappers: `svrev_b8`, `svrev_b16`, `svrev_b32`, `svrev_b64`.
- Vector reverse wrappers for `f32`, `f64`, signed integer, and unsigned integer vectors.

The direct signed/float/predicate implementations declare local `unsafe extern "unadjusted"` LLVM symbols such as `llvm.vector.reverse.nxv4f32` or `llvm.vector.reverse.nxv16i8`. Predicate granularities other than B8 convert `svbool_t` through `sve_into()` to the narrower predicate representation (`svbool8_t`, `svbool4_t`, `svbool2_t`) and convert back. Unsigned vector reverse wrappers delegate to the signed implementation through `as_signed()` and `as_unsigned()`.

### Reverse-Within-Element APIs

Lines 35375-35714 cover:

- `svrevb_*_{m,x,z}` for reversing bytes within 16-, 32-, and 64-bit elements.
- `svrevh_*_{m,x,z}` for reversing halfwords within 32- and 64-bit elements.
- `svrevw_*_{m,x,z}` for reversing words within 64-bit elements.

For each signed base implementation, the `_m` form calls an LLVM SVE intrinsic (`llvm.aarch64.sve.revb.*`, `revh.*`, or `revw.*`) with an inactive vector and a predicate converted to the correct lane width. The `_x` form delegates to `_m(op, pg, op)`, leaving inactive lanes unspecified in architectural terms but represented here by passing `op`. The `_z` form delegates to `_m(zero_vector, pg, op)` using `svdup_n_*`.

Unsigned variants do not declare their own LLVM symbols. They reinterpret via signed wrappers and cast back.

### Floating-Point Rounding APIs

Lines 35723-36148 define `_m`, `_x`, and `_z` forms for `f32` and `f64`:

- `svrinta`: round to nearest, ties away from zero.
- `svrinti`: round using current rounding mode, inexact.
- `svrintm`: round toward negative infinity.
- `svrintn`: round to nearest, ties to even.
- `svrintp`: round toward positive infinity.
- `svrintx`: round using current rounding mode, exact.
- `svrintz`: round toward zero.

The `_m` forms directly call LLVM symbols like `llvm.aarch64.sve.frintn.nxv4f32` with inactive vector, predicate, and operand. The `_x` and `_z` forms are thin delegations to `_m`: `_x` passes `op` as inactive, and `_z` passes a duplicated floating zero. Predicate conversion uses `svbool4_t` for `f32` lanes and `svbool2_t` for `f64` lanes.

These APIs are pure vector operations from Rust's perspective except that the exact/inexact/current-rounding-mode variants depend on floating-point environment semantics exposed by the target backend.

### Reciprocal Square Root and Scale APIs

Lines 36157-36209 define:

- `svrsqrte_f32`, `svrsqrte_f64`: reciprocal square-root estimate, using `llvm.aarch64.sve.frsqrte.x.*`.
- `svrsqrts_f32`, `svrsqrts_f64`: reciprocal square-root step, using `llvm.aarch64.sve.frsqrts.x.*`.

Lines 36221-36328 define `svscale_f32_*` and `svscale_f64_*`. The `_m` form calls `llvm.aarch64.sve.fscale.*` with a floating vector, integer exponent vector, and predicate. The scalar-operand forms `svscale_n_f32_*` and `svscale_n_f64_*` duplicate the scalar exponent with `svdup_n_s32` or `svdup_n_s64` and delegate to the vector form. The `_x` and `_z` variants again delegate through `_m`, with inactive lanes as `op1` or zeroed via `svdup_n_f*`.

### Select APIs

Lines 36337-36427 define `svsel_b`, `svsel_f32`, `svsel_f64`, `svsel_s8`, `svsel_s16`, `svsel_s32`, `svsel_s64`, `svsel_u8`, `svsel_u16`, `svsel_u32`, and `svsel_u64`.

These are implemented as calls to `simd_select_bitmask(pg, op1, op2)` inside an unsafe block. The predicate chooses lanes from `op1` where active and `op2` where inactive. Unlike many other wrappers in this chunk, these do not use local LLVM extern declarations.

### Tuple Setter APIs

Lines 36435-36696 define:

- `svset2_*<const IMM_INDEX: i32>` for two-vector tuples.
- `svset3_*<const IMM_INDEX: i32>` for three-vector tuples.
- `svset4_*<const IMM_INDEX: i32>` for four-vector tuples.

Each function delegates to tuple methods like `tuple.set::<IMM_INDEX>(x)`. The const generic index is a compile-time immediate lane in the tuple, not a runtime branch. The chunk does not include the tuple type or `set` method definitions; those are cross-file/cross-chunk dependencies.

### First-Fault Register and Splice APIs

Line 36706 defines `svsetffr()`, which calls `llvm.aarch64.sve.setffr`. This function is not marked `unsafe`, but it has architectural state side effects: it sets the SVE first-fault register.

Lines 36719-36824 define `svsplice_*` for `f32`, `f64`, signed integers, and unsigned integers. The signed/float implementations call `llvm.aarch64.sve.splice.*`; unsigned wrappers delegate through signed casts. Predicate conversion tracks element width.

### Square Root APIs

Lines 36833-36886 define `svsqrt_f32_{m,x,z}` and `svsqrt_f64_{m,x,z}`. The `_m` forms call `llvm.aarch64.sve.fsqrt.*`; `_x` delegates with `op` as inactive, and `_z` delegates with zero inactive lanes.

### Store APIs

Lines 36898-40227 are unsafe store APIs. Their public safety docs consistently state pointer/provenance and dereference requirements for active lanes governed by `pg`. These functions are where the chunk's largest safety surface lives.

Contiguous `svst1_*` stores:

- `svst1_f32`, `svst1_f64`, `svst1_s8`, `svst1_s16`, `svst1_s32`, `svst1_s64` call direct LLVM symbols `llvm.aarch64.sve.st1.*`.
- Unsigned variants `svst1_u8`, `svst1_u16`, `svst1_u32`, `svst1_u64` delegate to signed variants with pointer/data casts.

Scatter full-width stores:

- Index forms include signed and unsigned 32-bit or 64-bit vector indices: `svst1_scatter_s32index_*`, `svst1_scatter_s64index_*`, `svst1_scatter_u32index_*`, `svst1_scatter_u64index_*`.
- Offset forms include signed and unsigned byte offsets: `svst1_scatter_s32offset_*`, `svst1_scatter_s64offset_*`, `svst1_scatter_u32offset_*`, `svst1_scatter_u64offset_*`.
- Base-vector forms use `bases: svuint32_t` or `bases: svuint64_t` as lane-wise addresses: `svst1_scatter_u32base_*`, `svst1_scatter_u64base_*`, plus scalar `index` or `offset` variants.

The signed/float base implementations declare LLVM scatter symbols. Several unsigned versions delegate through signed data and/or signed pointer conversions. Pointer-base scatter forms use `base.as_ptr()` when passing a raw base to LLVM. Base-vector forms document that the address values lack Rust provenance and are similar to exposed-provenance pointer reconstruction.

Vector-number stores:

- `svst1_vnum_*` store one vector at `base.offset(svcnt*() as isize * vnum as isize)`.
- The element count helper is selected by element width: `svcntb`, `svcnth`, `svcntw`, or `svcntd`.

Narrow stores:

- `svst1b_*`, `svst1h_*`, and `svst1w_*` store only byte, halfword, or word portions of wider lane values.
- These include direct contiguous narrow stores, scatter offset/index forms, base-vector forms, and vnum forms.
- Narrow unsigned wrappers commonly delegate to signed equivalents by casting data and base pointers.

Tuple stores:

- `svst2_*` stores two-vector tuples by extracting elements via `svget2_*::<0>` and `svget2_*::<1>` and passing both vectors to `llvm.aarch64.sve.st2.*`.
- `svst2_vnum_*` adjusts the base pointer by `VL * vnum` using `svcnt*()` and delegates to `svst2_*`.
- `svst3_*` begins at line 39915 and stores three-vector tuples by extracting `svget3_*::<0..2>` and calling `llvm.aarch64.sve.st3.*`.
- `svst3_vnum_*` begins at line 40125. This chunk includes variants through `svst3_vnum_u32`; `svst3_vnum_u64` starts after this chunk.

## Control Flow Patterns

The generated control flow is intentionally shallow:

- Direct wrappers declare a local `unsafe extern "unadjusted"` function and immediately call it.
- `_x`, `_z`, `_n`, and unsigned wrappers are one-line delegations to canonical vector/signed `_m` implementations.
- Predicate type adaptation is handled by `pg.sve_into()` where LLVM expects `svbool8_t`, `svbool4_t`, or `svbool2_t`.
- Unsigned integer operations frequently reuse signed intrinsics with `as_signed()` and `as_unsigned()`.
- Scalar exponent variants duplicate scalars into SVE vectors via `svdup_n_*`.
- Tuple stores and setters use const-generic accessors/mutators rather than runtime indexing.
- Vnum stores calculate a shifted pointer from the runtime vector length and then call the non-vnum store.

There are no loops, match statements, or dynamic dispatch in this chunk. Runtime behavior is delegated almost entirely to LLVM intrinsics and target instructions.

## State and Side Effects

Most non-store wrappers are pure vector transformations at the Rust API level, subject to target floating-point behavior and SVE lane-length semantics. Important state and side effects include:

- `svsetffr()` mutates the architectural first-fault register.
- All `svst*` APIs perform memory writes for active predicate lanes and are therefore `unsafe`.
- Scatter stores can write non-contiguous addresses and may alias each other lane-to-lane; Rust does not validate address uniqueness.
- Base-vector scatter APIs treat integer lanes as addresses and explicitly lack Rust pointer provenance.
- Vnum stores depend on runtime scalable vector length via `svcntb`, `svcnth`, `svcntw`, or `svcntd`.
- Rounding APIs that use current rounding mode or exact/inexact behavior depend on target floating-point mode semantics as lowered by LLVM.

## Dependencies

Internal dependencies visible in this chunk:

- SVE vector and predicate types: `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svfloat32_t`, `svfloat64_t`, `svint*_t`, `svuint*_t`, and tuple types `sv* x2_t`, `sv* x3_t`, `sv* x4_t`.
- Conversion helpers and traits/methods: `sve_into()`, `as_signed()`, `as_unsigned()`, pointer `as_signed()`, tuple `as_signed()`, and tuple `set::<IMM_INDEX>()`.
- Duplication helpers: `svdup_n_f32`, `svdup_n_f64`, `svdup_n_s32`, `svdup_n_s64`, plus zero duplicators for integer and float element types.
- Selection helper: `simd_select_bitmask`.
- Tuple extraction helpers: `svget2_*::<N>` and `svget3_*::<N>`.
- Runtime vector-length helpers: `svcntb`, `svcnth`, `svcntw`, `svcntd`.
- Rust raw pointer methods: `offset` and pointer conversion helpers.
- Compiler intrinsic: `crate::intrinsics::transmute_unchecked`.
- LLVM intrinsic link names under `llvm.vector.reverse.*` and `llvm.aarch64.sve.*`.

External dependencies not defined in this chunk include the SVE type definitions, conversion trait implementations, tuple accessors, `simd_select_bitmask`, `svdup_n_*`, `svcnt*`, and most adjacent generated variants.

## Risks and Correctness Concerns

- The reinterpret functions rely on `transmute_unchecked` between scalable vector types. Correctness depends on all involved SVE vector representations being ABI-compatible for bit reinterpretation.
- Predicate conversions must match element granularity exactly. A wrong `svbool*_t` type would produce incorrect lane masking or backend type mismatch.
- Many unsigned wrappers reuse signed implementations. This is correct for bitwise-preserving operations and stores, but any future semantic operation added in this pattern would need review for signedness-sensitive behavior.
- `_x` forms delegate by passing the operand as inactive lanes. This matches the generated convention here, but consumers must not assume inactive lanes have a semantically meaningful preserved value beyond the intrinsic contract.
- Store wrappers are unsafe but do not perform runtime pointer checks. Active lanes require valid writable memory, proper alignment when required by the target, and valid offset/provenance behavior.
- `base.offset(svcnt*() as isize * vnum as isize)` can overflow `isize` or violate `pointer::offset` requirements if callers pass invalid `vnum` or insufficient allocation bounds.
- Scatter APIs can compute invalid addresses from base plus index/offset vectors, and base-vector scatter APIs use address integers without Rust provenance. These are explicitly documented but remain a high-risk API surface.
- Lane-wise scatter stores may target the same address more than once. The chunk does not define ordering guarantees for duplicate active target addresses.
- The local `unsafe extern "unadjusted"` declarations are tightly coupled to LLVM intrinsic names and scalable vector signatures. Backend renames or signature changes would break codegen.
- `svsetffr()` exposes an architectural side effect through a safe function; its safety is architectural rather than memory-unsafe, but it can affect later first-faulting operations outside this chunk.

## Unresolved Cross-Chunk References

- The chunk starts after earlier `svreinterpret_u32_*` variants, so the full reinterpret matrix must be completed by the preceding chunk.
- The chunk ends before `svst3_vnum_u64` and all `svst4_*` APIs that immediately follow, so tuple-store coverage is incomplete at this boundary.
- Definitions for SVE vector types, predicate aliases, tuple types, and conversion helpers are outside this chunk.
- Implementations of `svdup_n_*`, `svcnt*`, `svget2_*`, `svget3_*`, and tuple `set` are outside this chunk.
- The safety docs refer to Rust pointer APIs and exposed provenance concepts whose normative behavior is outside this generated file.
- Test behavior depends on `assert_instr` infrastructure and target-specific LLVM lowering outside this chunk.

## Summary

This chunk is generated binding code from the SVE intrinsic surface. The non-memory APIs are mostly single-instruction wrappers or simple delegations among `_m`, `_x`, `_z`, scalar, signed, and unsigned forms. The memory APIs from `svst1` through partial `svst3` form the main safety-critical surface: they expose contiguous, scatter, narrow, vnum, and tuple stores while relying on caller-provided pointer validity, predicate masking, runtime vector-length arithmetic, and LLVM SVE intrinsic lowering.
