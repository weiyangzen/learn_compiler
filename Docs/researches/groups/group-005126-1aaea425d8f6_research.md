## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpuo.c`
- Purpose: CodeGen coverage for floating-point unordered-compare ACLE intrinsics `svcmpuo_*` over `f16/f32/f64`, including scalar-second-operand `_n_` forms; verifies both C and C++ entry points and overloaded/non-overloaded naming.
- Important symbols/config: `MODE_ATTR` switches to `__arm_streaming` under SME; `SVE_ACLE_FUNC` abstracts overloaded vs full names; `RUN` lines require `+sve`, also compile under `+sme`, and check IR after `mem2reg,tailcallelim`.
- Integration, dependencies, risks, study notes: depends on `<arm_sve.h>` and LLVM intrinsics `llvm.aarch64.sve.fcmpuo.*` plus `convert.from/to.svbool`; scalar `_n_` cases explicitly splat the scalar with `insertelement`/`shufflevector`; main risk is predicate-width conversion drift by element size and wrong scalar-splat lowering for `float16_t`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cnot.c`
- Purpose: verifies `svcnot` lowering for signed/unsigned integer element types across `_z`, `_m`, and `_x` policy variants.
- Important symbols/config: same `MODE_ATTR` and `SVE_ACLE_FUNC` pattern; `_z` tests zeroing inactive lanes, `_m` passes an explicit `inactive` vector, `_x` expects `undef`; 8-bit cases use the full `svbool_t` directly, wider lanes require `convert.from.svbool`.
- Integration, dependencies, risks, study notes: lowers to `llvm.aarch64.sve.cnot.*`; this file is mostly about policy semantics and predicate narrowing, so the sharp edge is preserving exact inactive-lane behavior and choosing the correct predicate shape for 16/32/64-bit element widths.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cnt.c`
- Purpose: tests `svcnt` vector count intrinsics over signed, unsigned, floating, and `bf16` operands, with `_z/_m/_x` variants and result types that are unsigned vectors of matching lane width.
- Important symbols/config: uses `MODE_ATTR`, `SVE_ACLE_FUNC`, overloaded/non-overloaded forms, and C/C++ builds; integer and float cases check `llvm.aarch64.sve.cnt.*` overload selection by lane type.
- Integration, dependencies, risks, study notes: depends on `<arm_sve.h>` plus `convert.from.svbool`; `_z/_m/_x` again encode zero/inactive/undef policies; the visible oddity is the `bf16` trio carrying `expected-warning` for implicit declaration while still asserting IR, which makes this file useful for spotting header-vs-builtin declaration drift as well as lowering regressions.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntb.c`
- Purpose: scalar CodeGen test for `svcntb()` and `svcntb_pat(...)`, proving both runtime vector-length queries and pattern-enum lowering/constant folding.
- Important symbols/config: `MODE_ATTR` is SME-aware; bare `svcntb()` lowers to `llvm.vscale.i64()` shifted left by 4, while `svcntb_pat` either folds to constants for small fixed patterns or lowers to `llvm.aarch64.sve.cntb(i32 imm)`.
- Integration, dependencies, risks, study notes: depends only on `<arm_sve.h>` and pattern enums such as `SV_POW2`, `SV_VL1..SV_VL256`, `SV_MUL3`, `SV_MUL4`, `SV_ALL`; the main thing to study is exactly which enums are constant-folded versus passed through as immediate pattern codes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntd.c`
- Purpose: same coverage shape as `cntb`, but for doubleword element counts via `svcntd()` and `svcntd_pat(...)`.
- Important symbols/config: bare `svcntd()` is `llvm.vscale.i64()` shifted left by 1; patterned forms map to `llvm.aarch64.sve.cntd(i32 imm)` unless the count is compile-time fixed and folded directly.
- Integration, dependencies, risks, study notes: validates frontend constant folding and correct enum-to-immediate encoding for the `cntd` builtin family; useful ABI-wise because these scalar length queries are part of vector-length-dependent code generation rather than normal vector IR operations.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cnth.c`
- Purpose: scalar test for halfword lane counts through `svcnth()` and `svcnth_pat(...)`.
- Important symbols/config: no overloaded-form macro here; `svcnth()` lowers to `llvm.vscale.i64()` shifted left by 3, and selected pattern enums are folded to constants while others call `llvm.aarch64.sve.cnth(i32 imm)`.
- Integration, dependencies, risks, study notes: checks the frontend’s pattern handling rather than vector dataflow; risk is mismatched pattern-code mapping or missed constant folding around thresholds like `SV_VL16` and larger enum cases.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntp.c`
- Purpose: verifies predicate population-count intrinsics `svcntp_b8/b16/b32/b64`, which count active elements in `op` under controlling predicate `pg`.
- Important symbols/config: `MODE_ATTR` supports SME streaming; `b8` uses raw `svbool_t`, while `b16/b32/b64` first narrow both `pg` and `op` with `convert.from.svbool` before calling `llvm.aarch64.sve.cntp.*`.
- Integration, dependencies, risks, study notes: this file is about predicate representation, not data vectors; the primary risk is using the wrong predicate width for the lane granularity, since both arguments are masks and both must be converted consistently.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntw.c`
- Purpose: scalar count-width test for word lanes through `svcntw()` and `svcntw_pat(...)`.
- Important symbols/config: `svcntw()` becomes `llvm.vscale.i64()` shifted left by 2; `svcntw_pat` mixes direct constant returns for small fixed patterns with `llvm.aarch64.sve.cntw(i32 imm)` for general encodings.
- Integration, dependencies, risks, study notes: this complements `cntb/cnth/cntd` and confirms the per-element-size scale factor in CodeGen; study the enum cases because they implicitly document Clang’s current folding policy for vector-length pattern queries.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_compact.c`
- Purpose: tests `svcompact` lowering for `s32/s64/u32/u64/f32/f64`, i.e. pack active lanes selected by the predicate into the front of the result vector.
- Important symbols/config: only `SVE_ACLE_FUNC` is needed here; overloaded and non-overloaded C/C++ entry points are checked, and all cases use `convert.from.svbool` before `llvm.aarch64.sve.compact.*`.
- Integration, dependencies, risks, study notes: depends on `<arm_sve.h>` and compact intrinsics only; notable scope limit is that this prompt shows only 32/64-bit integer and float coverage, so any conclusions about 8/16-bit support would be outside the visible evidence.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create2.c`
- Purpose: ABI-oriented test for tuple construction intrinsic `svcreate2_*`, covering integer, unsigned, FP, `mf8`, and `bf16` x2 tuples.
- Important symbols/config: `ATTR` becomes `__arm_streaming` under SME; `SVE_ACLE_FUNC` handles overloaded spelling; IR is plain aggregate construction with `insertvalue`, not a target intrinsic, which is the key ABI fact.
- Integration, dependencies, risks, study notes: depends on tuple typedefs from `<arm_sve.h>`; useful for binary-tooling study because it shows x2 tuples are represented as LLVM aggregates of two scalable vectors, with `mf8` materialized as `i8` lanes and `bf16` as `bfloat`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create3.c`
- Purpose: extends tuple-construction coverage to `svcreate3_*` for x3 tuple types across the same scalar/vector element families as `create2`.
- Important symbols/config: same `ATTR`/`SVE_ACLE_FUNC` setup; every function lowers to a sequence of three `insertvalue` operations building `{ vec, vec, vec }`.
- Integration, dependencies, risks, study notes: integration role is ABI stability for multi-vector tuple returns and arguments; the main study point is that Clang models these as ordinary LLVM aggregates, so tooling that inspects IR or ABI boundaries should expect no dedicated tuple intrinsic.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_create4.c`
- Purpose: analogous tuple ABI test for `svcreate4_*`, covering x4 tuple construction for integer, unsigned, FP, `mf8`, and `bf16`.
- Important symbols/config: uses `ATTR` and `SVE_ACLE_FUNC`; lowering is four `insertvalue` steps into a 4-member scalable-vector aggregate; parameter naming uses `x0/x1/x2/x4` rather than `x3`, but the IR proves names are irrelevant to ABI shape.
- Integration, dependencies, risks, study notes: this is directly relevant to binary tooling because x4 tuples return as `{ vec, vec, vec, vec }`; the visible risk is mostly human confusion from the fourth parameter name rather than codegen ambiguity.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvt-bfloat.c`
- Purpose: tests `svcvt_bf16_f32_{x,z,m}` under `+bf16`, verifying conversion from `svfloat32_t` to `svbfloat16_t` with all three inactive-lane policies.
- Important symbols/config: requires both `+sve` and `+bf16`; `MODE_ATTR` supports SME streaming; `SVE_ACLE_FUNC` covers overloaded spellings; IR uses `llvm.aarch64.sve.fcvt.bf16f32.v2`.
- Integration, dependencies, risks, study notes: predicate input is narrowed to `nxv4i1`, result is `<vscale x 8 x bfloat>`, and `_x/_z/_m` map to `undef`/`zeroinitializer`/explicit inactive respectively; main risk is feature-gating drift or mishandling of the different source and destination lane counts in the bf16 conversion path.
