## `sources/llvm-project/clang/test/Sema/aarch64-incompat-sm-builtin-calls.cpp`
- Purpose: Sema regression test for AArch64 SME/SVE/NEON builtin call legality across `__arm_streaming`, `__arm_locally_streaming`, and `__arm_streaming_compatible` functions. The `RUN:` line enables `+sve`, `+sme`, `+sme2`, `+sve2`, `+neon`, `+bf16`, and `-Waarch64-sme-attributes`, then uses `-verify` to match expected diagnostics.
- Important symbols: functions like `incompat_neon_sm`, `incompat_sme_smc`, `missing_za`, `missing_zt0`, and lambda cases exercise `__builtin_neon_*`, `__builtin_sve_*`, SME intrinsics such as `svmops_za32_f32_m`, and state attributes like `__arm_inout("za")`, `__arm_new("za")`, `__arm_new("zt0")`.
- Dependencies/integration: depends on `arm_neon.h`, `arm_sme.h`, `arm_sve.h`; integrates with Clang’s target-attribute checking, builtin classification, and C++ lambda lowering rules.
- Risks/study notes: key edge cases are that lambdas are separate functions and do not inherit SME attributes unless explicitly annotated, locally-streaming SVE calls can warn on VL-dependent ABI hazards, and ZA/ZT0 state tracking is tested separately from streaming-mode legality.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-faminmax-no-faminmax.c`
- Purpose: verifies that `vamin*`/`vamax*` NEON intrinsics are rejected when `+neon` is enabled but `+faminmax` is not.
- Important symbols/config: global test vectors of `float16x*`, `float32x*`, `float64x2_t`; `test()` calls `vamin_f16`, `vaminq_f32`, `vamaxq_f64`, etc. `RUN:` uses `-emit-llvm -verify`.
- Dependencies/integration: depends on `<arm_neon.h>` inline wrappers carrying `target("faminmax")` requirements; this checks Clang’s feature gating on always-inline intrinsic definitions.
- Risks/study notes: diagnostics come from inline wrapper feature requirements, not parser-only checks; useful for separating extension availability from plain NEON availability.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-faminmax-no-neon.c`
- Purpose: complement to the previous test; verifies the same `vamin*`/`vamax*` APIs fail when `+faminmax` is present but `+neon` is absent.
- Important symbols/config: same intrinsic family and vector globals; `RUN:` flips the feature setup to `-target-feature +faminmax` only.
- Dependencies/integration: still relies on `<arm_neon.h>` wrappers, but here the expected failure is the baseline `neon` requirement rather than the secondary `faminmax` requirement.
- Risks/study notes: shows feature dependencies are conjunctive; a subfeature does not imply the base SIMD feature in Clang’s semantic model.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/bfloat16.c`
- Purpose: exhaustive immediate-range validation for BF16 NEON intrinsics, using valid low/high boundary values and invalid `-1` / one-past-end values.
- Important symbols/config: covers lane duplication/extraction/set/copy, lane loads/stores, BF16 dot-product (`vbfdot*`) and BF16 multiply-accumulate (`vbfmlal*`, `vbfmlalt*`). `RUN:` requires `+neon +bf16`.
- Dependencies/integration: depends on `<arm_neon.h>` and `<arm_bf16.h>` type/intrinsic definitions; integrates with Clang’s constant-immediate argument validation logic for BF16 forms.
- Risks/study notes: broad but mechanical coverage; the useful pattern is mapping each intrinsic family to the exact lane cardinality implied by source vector width.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/conversions.c`
- Purpose: validates immediate shift/fraction-bit ranges for scalar and vector conversion intrinsics between float/int types.
- Important symbols/config: tests `vcvt*_n_*` families for `f32`, `f64`, `s32`, `u32`, `s64`, `u64`, using legal ranges `1..32` or `1..64` depending on element width.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers encoding immediate constraints; integrates with constant-expression checking in Sema.
- Risks/study notes: range limits are width-derived and easy to regress if wrappers or builtin metadata drift; this file is a compact reference for those per-type bounds.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/copy-vector-lane.c`
- Purpose: lane-index range test for `vcopy_*` intrinsics across signed, unsigned, polynomial, and floating-point element types.
- Important symbols/config: covers `vcopy_lane_*`, `vcopyq_lane_*`, `vcopy_laneq_*`, `vcopyq_laneq_*`, with destination/source lane indices both validated.
- Dependencies/integration: depends on `<arm_neon.h>` and Clang’s per-overload immediate checking for both lane operands.
- Risks/study notes: this is dual-index coverage, so regressions can hide if only one operand is validated; element width changes the valid lane count throughout.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/dotprod.c`
- Purpose: immediate-range validation for NEON dot-product intrinsics when `+dotprod` is enabled.
- Important symbols/config: tests `vdot*_u32` and `vdot*_s32` lane/laneq variants, with legal selector ranges tied to 8-bit source packing (`0..1` or `0..3`).
- Dependencies/integration: `RUN:` enables `+v8.2a +dotprod`; depends on `<arm_neon.h>` definitions for the dot-product extension.
- Risks/study notes: good reference for how lane selectors correspond to grouped byte sublanes rather than accumulator width.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/extract-elt-from-vector.c`
- Purpose: checks range enforcement for element-extraction intrinsics from vector lanes.
- Important symbols/config: covers `vdupb/h/s/d_*`, `vget_lane_*`, `vgetq_lane_*` over integer, unsigned, float, and polynomial types, including `f16`.
- Dependencies/integration: depends on `<arm_neon.h>` immediate metadata for extract-style wrappers.
- Risks/study notes: scalar-return intrinsics and generic `vget*` must agree on bounds; the file is useful for mapping lane counts by vector shape.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/extract-vector-from-vectors.c`
- Purpose: validates the immediate offset argument to `vext*` vector-extract operations.
- Important symbols/config: exercises `vext`/`vextq` for signed, unsigned, float, and polynomial types; legal ranges are `0..lanes-1`.
- Dependencies/integration: depends on `<arm_neon.h>` and tests constant-range checking for byte/halfword/word/dword granularity.
- Risks/study notes: despite similar source shape, valid maxima differ sharply with element width; this catches off-by-one mistakes in wrapper generation.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-scalar.c`
- Purpose: immediate-range test for FP16 scalar conversion intrinsics introduced with ARMv8.2-A FP16 support.
- Important symbols/config: tests `vcvth_n_*_*` forms for `s16/s32/s64/u16/u32/u64 <-> f16`, with valid immediate range `1..16`.
- Dependencies/integration: `RUN:` enables `+neon +v8.2a`; includes `<arm_fp16.h>` in addition to `<arm_neon.h>`.
- Risks/study notes: scalar FP16 forms have narrower bounds than 32/64-bit conversion families; this file isolates those rules cleanly.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-v84.c`
- Purpose: range validation for ARMv8.4-A FP16 widening fused multiply-add/subtract lane intrinsics.
- Important symbols/config: covers `vfmlal*`/`vfmlsl*` low/high and lane/laneq variants over `float16x4_t`/`float16x8_t` sources and `float32x2_t`/`float32x4_t` accumulators.
- Dependencies/integration: `RUN:` enables `+v8.4a`; depends on `<arm_neon.h>` immediate constraints for newer FP16 widening forms.
- Risks/study notes: the file is mostly extension-surface coverage; high/low variants should share the same lane bounds, so mismatches here would point to wrapper generation bugs.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fp16-vector.c`
- Purpose: broad immediate-range coverage for FP16 vector/scalar multiply, extended multiply, fused multiply-accumulate, and conversion intrinsics.
- Important symbols/config: tests `vmul*`, `vmulx*`, `vfma*`, `vfms*`, `vfm[a/s]h*`, and `vcvt*_n_*` FP16 forms using both vector and scalar half-precision operands.
- Dependencies/integration: requires `+neon +v8.2a`, includes `<arm_fp16.h>`; integrates with NEON wrapper range metadata across many overloaded names.
- Risks/study notes: one comment notes `vcvtq_n_f16_u16` is covered elsewhere, so this file is intentionally partial; useful for comparing lane rules between vector and scalar-half forms.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/fused-multiply-accumulate.c`
- Purpose: range checks for non-FP16 fused multiply-add/subtract lane intrinsics on `f32` and `f64`.
- Important symbols/config: covers `vfma*`, `vfms*`, and scalar forms `vfmas/vfmss/vfmad/vfmsd`, with lane/laneq variants.
- Dependencies/integration: depends on `<arm_neon.h>` only; tests wrapper metadata for both 2-lane and 4-lane source vectors.
- Risks/study notes: scalar helper forms should stay aligned with vector forms on legal lane sets; this file can catch divergence between overload families.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/luti.c`
- Purpose: range validation for LUTI table-lookup intrinsics, covering 2-bit and 4-bit indexed forms.
- Important symbols/config: tests `vluti2*` and `vluti4*` families for `u8/s8/p8/u16/s16/f16/bf16/p16` and `_x2` aggregate-return variants; `RUN:` enables `+lut +bf16`.
- Dependencies/integration: depends on `<arm_neon.h>` and newer AArch64 LUT extension intrinsic wrappers.
- Risks/study notes: lane selectors here encode lookup-table slice selection, not element positions in the result vector; the mixed scalar/vector table-source patterns are easy places for metadata bugs.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/matrix-multiplication.c`
- Purpose: validates lane ranges for mixed signed/unsigned dot-product style intrinsics added with newer matrix/DOT support.
- Important symbols/config: tests `vusdot*` and `vsudot*` lane/laneq variants over `int8`/`uint8` multiplicands and `int32` accumulators; `RUN:` enables `+v8.6a`.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers for Armv8.6-A matrix-related integer dot operations.
- Risks/study notes: this file is narrowly focused on immediate validation, not numerical semantics; useful for understanding the selector ranges on packed 8-bit dot forms.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/multiply-extended.c`
- Purpose: immediate-range tests for extended-precision multiply intrinsics on `f32` and `f64`.
- Important symbols/config: covers `vmulx*` vector and scalar forms (`vmulxs`, `vmulxd`) with lane and laneq selectors.
- Dependencies/integration: depends on `<arm_neon.h>` and Clang’s wrapper metadata for extended multiply rather than fused operations.
- Risks/study notes: lane ranges mirror the fused multiply files, so inconsistencies between `vmulx*` and `vfma*` families would be suspicious.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/saturating-multiply-accumulate.c`
- Purpose: checks lane-index bounds for saturating doubling multiply-accumulate/subtract-and-widen intrinsics.
- Important symbols/config: covers `vqdmlal*`, `vqdmlsl*`, scalar helper forms (`vqdmlalh`, `vqdmlals`, `vqdmlslh`, `vqdmlsls`), and high/laneq variants for `s16` and `s32`.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers for widening saturating arithmetic families.
- Risks/study notes: mixes vector, scalar, high-half, and laneq overloads; this is a dense reference for how widening families split between 4-lane/8-lane and 2-lane/4-lane sources.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/saturating-multiply-by-scalar-and-widen.c`
- Purpose: immediate-range validation for saturating multiply-by-element, widening, and rounded high-half families.
- Important symbols/config: tests `vqdmull*`, `vqdmulh*`, `vqrdmulh*` and scalar helpers (`vqdmullh`, `vqdmulhh`, `vqrdmulhh`, `vqdmulls`, `vqdmulhs`, `vqrdmulhs`) for `s16` and `s32`.
- Dependencies/integration: depends on `<arm_neon.h>`; integrates with a large set of related scalar/vector overloads sharing lane metadata.
- Risks/study notes: broad mechanical coverage, but valuable because the same lane-rule must propagate consistently across widening, non-widening, high-half, and rounded variants.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/set-lanes-to-value.c`
- Purpose: validates lane indices for duplication intrinsics that broadcast one selected element across a vector.
- Important symbols/config: covers `vdup_lane_*`, `vdupq_lane_*`, `vdup_laneq_*`, `vdupq_laneq_*` over signed, unsigned, float, and polynomial types.
- Dependencies/integration: depends on `<arm_neon.h>`; the file is the set-lane counterpart to extract/copy tests.
- Risks/study notes: duplication from narrow versus wide source vectors is the key distinction; valid maxima track source vector lane count, not destination width.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/set-vector-lane.c`
- Purpose: immediate-range tests for inserting a scalar into a chosen vector lane.
- Important symbols/config: covers `vset_lane_*` and `vsetq_lane_*` for integer, float, polynomial, and `f16` types; a comment notes some unsigned forms are tested elsewhere.
- Dependencies/integration: depends on `<arm_neon.h>`; validates insertion-wrapper metadata rather than extraction or duplication.
- Risks/study notes: partial coverage is intentional, so this file should be read with the comment in mind; lane bounds remain type-width driven and consistent with `vget`/`vdup`.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/sqrdmlah-ranges.c`
- Purpose: lane-range validation for saturating rounded doubling multiply-accumulate/subtract-by-element intrinsics.
- Important symbols/config: tests `vqrdmlah*` and `vqrdmlsh*` families, including scalar helper forms and lane/laneq variants for `s16` and `s32`; `RUN:` enables `+v8.1a`.
- Dependencies/integration: depends on `<arm_neon.h>` wrappers for the v8.1 rounded saturating MAC instructions.
- Risks/study notes: scalar helper names (`vqrdmlahs`, `vqrdmlshs`, `vqrdmlahh`, `vqrdmlshh`) are easy to overlook; this file ensures they share the same selector semantics as vector forms.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vcmla.c`
- Purpose: validates lane selector bounds for complex multiply-accumulate intrinsics and rotation variants.
- Important symbols/config: covers `vcmla*` and `vcmla_rot90/180/270*` for `f16` and `f32`, including lane and laneq forms; `RUN:` enables `+v8.3a`.
- Dependencies/integration: depends on `<arm_neon.h>` and `<arm_fp16.h>` for complex arithmetic intrinsics introduced with Arm complex-number support.
- Risks/study notes: selector ranges differ between `f16` and `f32` because complex pairs are packed differently; one function named `test_vcmlaq_rot180_laneq_f32` actually calls `vcmlaq_rot90_laneq_f32`, which is notable as visible test content.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-load.c`
- Purpose: exhaustive immediate-range validation for lane-indexed load/store-like intrinsics across many element types and tuple vector aggregates.
- Important symbols/config: covers `vld1/2/3/4*_lane_*`, `vld1/2/3/4q_lane_*`, plus AArch64-specific `vldap1*` and `vstl1*` lane forms for 64-bit integer, polynomial, and `f64` types.
- Dependencies/integration: depends on `<arm_neon.h>` and tests wrapper metadata for scalar-pointer plus vector-lane APIs spanning signed/unsigned/float/polynomial/half types.
- Risks/study notes: this is one of the broadest range suites in the set; the same structural rule repeats across tuple arities, making it useful for spotting generator-wide off-by-one bugs in intrinsic headers.
