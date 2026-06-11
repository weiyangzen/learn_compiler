## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_extw.c`
- Purpose: CodeGen coverage for `svextw` ACLE intrinsics on AArch64 SVE/SME, verifying sign/zero extension of 32-bit lanes into 64-bit vectors.
- Important symbols/config: `MODE_ATTR` becomes `__arm_streaming` under `__ARM_FEATURE_SME`; `SVE_ACLE_FUNC` switches between overloaded and non-overloaded naming; RUN lines test C/C++, overloaded forms, IR emission, and assembly acceptance under both `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>`, LLVM intrinsics `llvm.aarch64.sve.sxtw.*`, `llvm.aarch64.sve.uxtw.*`, and predicate narrowing via `llvm.aarch64.sve.convert.from.svbool.*`.
- Integration role: Confirms Clang lowers `_z`, `_m`, `_x` policy variants correctly: zeroing inactive lanes, preserving `inactive`, or using `undef` for inactive lanes.
- Risks: The test is very IR-shape-specific; backend or canonicalization changes in inactive-lane representation or predicate conversion could require check updates without changing semantics.
- Study notes: This file is a clean example of how ACLE policy suffixes map into LLVM IR operand conventions.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_fmmla-f32f16.c`
- Purpose: Verifies `svmmla_f32_f16` lowers to the SVE matrix multiply-accumulate intrinsic for FP32 accumulation from FP16 inputs.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2)` handles overloaded vs explicit names; RUN lines require `+sve` and `+sve-f16f32mm`; `REQUIRES: aarch64-registered-target`.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.fmmla.nxv4f32.nxv8f16`.
- Integration role: Ensures the frontend exposes the ACLE op only when the feature bit is enabled and emits the direct target intrinsic in both C and C++.
- Risks: Narrow scope, but feature-gating is critical here; missing or incorrect target-feature plumbing would silently invalidate the test’s premise.
- Study notes: Useful as a minimal example of extension-specific ACLE coverage with a single intrinsic and no predicate handling.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get2.c`
- Purpose: Tests tuple-element extraction for 2-way SVE tuple types (`svget2_*`) across integer, float, `mfloat8`, and `bfloat16`.
- Important symbols/config: `ATTR` maps to `__arm_streaming` under SME; overloaded/non-overloaded macro handling; RUN lines cover `+sve`, `+sme`, and combined `+sve +sme`.
- Dependencies: `<arm_sve.h>`; no target intrinsic calls here, only aggregate reconstruction with LLVM `insertvalue`/`extractvalue`.
- Integration role: Verifies ABI lowering for tuple arguments and constant-index extraction semantics from frontend-built aggregate values.
- Risks: These checks depend on Clang’s ABI coercion strategy for tuple structs. Frontend ABI refactors could change the IR while preserving source semantics.
- Study notes: The file shows that tuple extraction is modeled as aggregate manipulation rather than a dedicated backend intrinsic.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get3.c`
- Purpose: Same coverage pattern as `get2`, but for 3-element tuple types and constant extraction indices `0..2`.
- Important symbols/config: Same `ATTR` and `SVE_ACLE_FUNC` setup; C/C++, overloaded, SVE, SME, and mixed-feature assembly checks.
- Dependencies: `<arm_sve.h>` and LLVM aggregate ops (`insertvalue`/`extractvalue`).
- Integration role: Confirms Clang coerces `sv* x3` tuple parameters into three vector arguments and extracts the requested slot deterministically.
- Risks: Like `get2`, brittle against ABI/coercion changes; also assumes compile-time constant tuple index folding.
- Study notes: Compare with `get2`/`get4` to see the pattern scale purely by aggregate arity.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_get4.c`
- Purpose: Verifies `svget4_*` tuple extraction for 4-way tuples, including all major scalar element types plus `mf8`/`bf16`.
- Important symbols/config: Same overloaded macro and SME attribute pattern; explicit comment notes that Clang expands struct tuple parameters into one parameter per member.
- Dependencies: `<arm_sve.h>` and aggregate IR ops only.
- Integration role: Tests frontend ABI handling for the widest tuple family in this subset and confirms constant-index element access from coerced arguments.
- Risks: Highest ABI sensitivity among the tuple tests because of 4-member coercion; any tuple calling-convention change will invalidate the exact checks.
- Study notes: The comment about struct-to-parameter expansion is the key takeaway for understanding these `svgetN` tests.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_index.c`
- Purpose: Checks generation of vector index sequences via `svindex_*` for signed and unsigned integer element widths.
- Important symbols/config: `MODE_ATTR` adds streaming mode under SME; RUN lines only use direct intrinsic names, no overloaded-form macro.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.index.*`.
- Integration role: Confirms scalar `base`/`step` arguments are passed directly to SVE index-generation intrinsics for each lane width.
- Risks: Limited type coverage in this file: only integer forms are exercised, so float/index-like aliases are outside visible scope.
- Study notes: This is one of the simplest direct ACLE-to-LLVM mappings in the subset.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_insr.c`
- Purpose: Tests `svinsr` insertion of a scalar into the right side of a vector, across integer and floating types.
- Important symbols/config: `MODE_ATTR`, overloaded/non-overloaded `SVE_ACLE_FUNC`, and assembly/IR coverage for SVE and SME.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.insr.*`.
- Integration role: Ensures scalar element types lower to the correctly typed `insr` intrinsic without extra shims.
- Risks: `test_svinsr_n_bf16` intentionally expects an implicit-declaration warning for `svinsr_n_bf16`, so this file also tracks missing or nonstandard ACLE surface area. If the header later adds that API, the warning expectation will become stale.
- Study notes: The bf16 case is negative-coverage embedded in an otherwise positive CodeGen test.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lasta.c`
- Purpose: Verifies `svlasta_*`, which returns the last active element selected by a predicate.
- Important symbols/config: `MODE_ATTR`, overloaded-form macro, SVE/SME RUN lines, and scalar return-type coverage for integer, float, and bf16.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.lasta.*`, plus `convert.from.svbool.*` for element widths below 8-bit predicate granularity.
- Integration role: Confirms predicate narrowing and scalar extraction semantics from vectors.
- Risks: `test_svlasta_bf16` expects an implicit-declaration warning, indicating header/API support may lag backend intrinsic support; this makes the test sensitive to header evolution.
- Study notes: Compare with `lastb`; the distinction is entirely in the intrinsic family used after identical predicate conversion patterns.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lastb.c`
- Purpose: Mirrors `lasta` coverage for `svlastb_*`, validating “last before”/“last matching lane” style extraction through the `lastb` intrinsic family.
- Important symbols/config: Same macro/streaming setup as `lasta`; C/C++, overloaded, IR, and assembly acceptance coverage.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.lastb.*`, and `convert.from.svbool.*`.
- Integration role: Ensures each element type lowers to the correct scalar-returning backend intrinsic with proper predicate width conversion.
- Risks: Same bf16 warning-based negative coverage as `lasta`; IR checks are also tightly bound to exact predicate-conversion placement.
- Study notes: Best read side-by-side with `lasta.c`; the files mainly validate frontend selection of one intrinsic family vs another.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1.c`
- Purpose: Broad load coverage for `svld1`, `svld1_vnum`, and many gather-load forms, across scalar types, bf16/mf8, and multiple addressing modes.
- Important symbols/config: `MODE_ATTR`, overloaded/non-overloaded macro, `#ifndef __ARM_FEATURE_SME` gating for the large gather section, and RUN lines using `instcombine` in addition to `mem2reg`/`tailcallelim`.
- Dependencies: `<arm_sve.h>`; masked loads via `llvm.masked.load.*`; predicate conversion via `convert.from.svbool.*`; scalable-vector addressing via `llvm.vscale.i64`; gather families including `ld1.gather.scalar.offset`, `ld1.gather.sxtw`, `ld1.gather.uxtw`, and `ld1.gather.*index`.
- Integration role: This is a key frontend-to-LLVM lowering matrix for SVE loads:
  - Plain `svld1_*` lowers to masked loads with zero inactive lanes.
  - `svld1_vnum_*` computes scalable byte offsets using `vscale * 16`.
  - Gather variants cover scalar bases stored in vectors, scalar base plus vector offsets/indices, signed vs unsigned extension, and scalar extra offset/index forms.
- Risks: High maintenance cost and high brittleness because checks encode detailed address arithmetic, exact intrinsic family selection, and SME-specific exclusion of gather tests.
- Study notes: This file is the richest source here for understanding how ACLE addressing-mode suffixes map into distinct LLVM intrinsic families and offset-scaling logic.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1ro.c`
- Purpose: Tests `svld1ro_*` lowering for replicated read-only loads over many element types, including bf16 and mf8.
- Important symbols/config: Requires `+sve` and `+f64mm`; uses the overloaded/non-overloaded macro but no SME attribute logic.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.ld1ro.*`, and `convert.from.svbool.*` where needed.
- Integration role: Confirms Clang emits the dedicated `ld1ro` intrinsic instead of synthesizing the behavior from generic loads/shuffles.
- Risks: The `+f64mm` feature requirement is notable because the visible tests are broader than f64-specific behavior; if feature gating changes, this file may be overconstrained.
- Study notes: Good example of direct lowering to a specialized load intrinsic family with predicate-width adaptation.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1rq.c`
- Purpose: Verifies `svld1rq_*` lowering for replicate-quadword-style loads across integer, float, bf16, and mf8 element types.
- Important symbols/config: `MODE_ATTR` enables SME streaming attribute; overloaded/non-overloaded macro; RUN lines test SVE IR and SVE/SME assembly acceptance.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.ld1rq.*`, and `convert.from.svbool.*`.
- Integration role: Ensures the ACLE `ld1rq` family maps directly to the backend intrinsic family for each element width and type.
- Risks: As with `ld1ro`, checks are exact intrinsic-shape checks, so backend canonicalization changes would require updates even if semantics stay constant.
- Study notes: Together with `ld1` and `ld1ro`, this file rounds out three distinct load-lowering patterns: generic masked load, read-only replicate load, and replicate-quadword load.
