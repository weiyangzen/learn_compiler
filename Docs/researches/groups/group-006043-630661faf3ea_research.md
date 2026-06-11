## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-accumulate-by-scalar.c`
Purpose: semantic test for AArch64 NEON lane-immediate validation on multiply-accumulate intrinsics. It compiles with `%clang_cc1`, `-target-feature +neon`, `-ffreestanding`, and `-verify`, so the file is purely diagnostic-driven.

Important symbols/configuration: five test functions cover signed/unsigned integer and `f32` families. The core intrinsics are `vmla*`, `vmlaq*`, `vmlal*`, and their `lane`, `laneq`, `high_lane`, and `high_laneq` variants. Each call pattern checks valid lower/upper bounds and two invalid immediates (`-1` and one past the max), with `expected-error-re` enforcing the exact range diagnostic.

Dependencies/integration: depends on `<arm_neon.h>` and the AArch64 registered target. It exercises Clang’s intrinsic wrappers plus builtin immediate-range checking, not codegen.

Risks/study notes: coverage is broad but repetitive; if a wrapper’s lane metadata changes, many diagnostics fail at once. The range pattern is type-width-driven: 4-lane halfword vectors use `[0,3]`, 8-lane halfword vectors use `[0,7]`, 2-lane word vectors use `[0,1]`, 4-lane word vectors use `[0,3]`.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-by-scalar-and-widen.c`
Purpose: verifies immediate-lane range checking for widening multiply-by-scalar NEON intrinsics.

Important symbols/configuration: functions cover `vmull_lane_*`, `vmull_high_lane_*`, `vmull_laneq_*`, and `vmull_high_laneq_*` across `s16/s32/u16/u32`. The valid bounds match source lane count, while invalid cases probe `-1` and the first out-of-range positive index.

Dependencies/integration: uses `<arm_neon.h>` under `+neon` with `-verify`. It complements the accumulate/subtract files by targeting widening multiply specifically.

Risks/study notes: no runtime behavior is checked; only front-end constant-range enforcement is under test. The `high_*` forms still validate against the scalar-source vector’s lane count, not the widened destination width.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-by-scalar.c`
Purpose: checks lane-immediate validation for non-accumulating vector/scalar multiply intrinsics, including scalar-result forms.

Important symbols/configuration: covers `vmul_*`, `vmulq_*`, `vmuls_*`, `vmul_laneq_*`, `vmulq_laneq_*`, and `vmuls_laneq_*` for signed, unsigned, `f32`, and `f64`. The `f64` section is notable because 64-bit single-lane inputs only allow lane `0`, while `laneq` from `float64x2_t` allows `[0,1]`.

Dependencies/integration: `<arm_neon.h>`, `+neon`, `-verify`. The file adds coverage for scalar intrinsics like `vmuls_lane_f32` and `vmuld_lane_f64`, which stress a slightly different overload surface.

Risks/study notes: this file is a good map of how Clang models lane-immediate ranges across vector widths and scalar/vector return variants. If diagnostics move from wrapper-side checking to builtin-side checking, the same visible failures should still be preserved.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-subtract-by-scalar.c`
Purpose: semantic regression test for lane-immediate bounds on multiply-subtract intrinsics and their widening forms.

Important symbols/configuration: uses `vmls*`, `vmlsq*`, `vmlsl*`, `vmlsl_high_*`, `vmlsl_laneq_*`, and `vmlsl_high_laneq_*` across `s16/s32/u16/u32/f32`. Structure mirrors the accumulate file: valid low/high indices plus `-1` and max+1 failures.

Dependencies/integration: same Neon test harness setup as neighboring files. It ensures subtract-family wrappers carry the same immediate metadata as accumulate/multiply families.

Risks/study notes: high duplication means maintenance is mechanical, but that duplication is deliberate because each intrinsic spelling can be wired independently in headers/builtins.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-shift-left.c`
Purpose: validates immediate ranges for many left-shift NEON intrinsics, including saturating, widening, scalar, insert, and polynomial variants.

Important symbols/configuration: the file covers `vshl*`, `vqshl*`, `vqshlu*`, `vshll*`, `vsli*`, and scalar forms like `vshld_n_s64`, `vqshlb_n_s8`, `vslid_n_u64`. Most left-shift ranges are `[0, bits-1]`. A prominent comment documents an exception: widening left-shifts currently do not test the upper bound because `vcvt_f32_bf16` uses an out-of-bounds `vshll_n_s16`, forcing weaker checking elsewhere.

Dependencies/integration: `<arm_neon.h>` with `+neon`; pure Sema `-verify` coverage. The comment links this file to BF16 intrinsic implementation details elsewhere in the NEON headers/builtins.

Risks/study notes: the documented weakened behavior is the key risk; this file intentionally leaves a semantic gap for widening left-shift upper bounds. Study the distinction between arithmetic left shift, saturating left shift, left-shift-and-insert, and widening left shift, because each family has separate scalar/vector spellings and range rules.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-shift-right.c`
Purpose: exhaustive semantic test for right-shift immediate ranges across plain, rounding, accumulate, narrow, saturating, saturating-rounding, insert, and polynomial NEON intrinsics.

Important symbols/configuration: ranges differ from left shifts: most right-shift families require `[1, bits]`, so `0` is invalid. The file covers `vshr*`, `vrshr*`, `vsra*`, `vrsra*`, `vshrn*`, `vqshrn*`, `vqshrun*`, `vqrshrn*`, `vqrshrun*`, `vrshrn*`, `vsri*`, and scalar helpers such as `vqshrund_n_s64` or `vrsrad_n_u64`. Narrowing families use destination-width-derived upper bounds, e.g. `s16 -> s8` accepts `[1,8]`.

Dependencies/integration: `<arm_neon.h>` plus `-verify`. This is one of the densest immediate-range suites and likely guards a large amount of table-driven builtin metadata.

Risks/study notes: very high breadth but still purely diagnostic; it will not catch wrong codegen for legal immediates. The repeated `[1, N]` pattern is important because it differs from left-shift families’ `[0, N-1]`.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-store.c`
Purpose: checks lane-immediate validation for lane store intrinsics across scalar element types, vector widths, and tuple store widths.

Important symbols/configuration: covers `vst1_lane*`, `vst1q_lane*`, `vst2_lane*`, `vst2q_lane*`, `vst3_lane*`, `vst3q_lane*`, `vst4_lane*`, and `vst4q_lane*` for signed/unsigned integers, polynomial types, `f16/f32/f64`. The immediate always indexes the source vector lane; tuple width affects the intrinsic spelling but not the lane range.

Dependencies/integration: `<arm_neon.h>`, `+neon`, `-verify`. It exercises struct tuple types like `int8x8x3_t`, so it also indirectly depends on correct ACLE aggregate type declarations.

Risks/study notes: because the tuple overload surface is large, this file is useful for catching header-generation regressions. Pointer arguments are dummy placeholders; memory behavior is irrelevant here.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-target.c`
Purpose: tests that NEON and feature-specific intrinsics are accepted only inside functions with matching target attributes, and rejected otherwise.

Important symbols/configuration: uses function-level `__attribute__((target(...)))` for `dotprod`, `fullfp16`, `fp16fml`, `i8mm`, `bf16`, `f16mm`, `f16f32mm`, and architectural levels like `arch=armv8.1-a`, `armv8.3-a+fp16`, `armv8.5-a`. The `undefined` function intentionally calls all gated intrinsics without the required features and checks exact diagnostics such as `requires target feature 'dotprod'` or `'v8.3a'`.

Dependencies/integration: depends on `<arm_neon.h>` and Clang’s target-feature gating for always-inline intrinsic wrappers and builtin helpers. It covers both wrapper-level errors and builtin-specific messages like BF16 splat/load helpers.

Risks/study notes: this is an integration test for attribute parsing, target-feature propagation, and intrinsic availability. The BF16 section is particularly informative because some operations are accepted without extra diagnostics (`vcreate_bf16(10)`), while others require `bf16` explicitly.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-vector-types.c`
Purpose: validates Clang’s `neon_vector_type` and `neon_polyvector_type` attributes independently of system headers.

Important symbols/configuration: the file defines its own scalar typedefs, including a `USE_LONG` toggle to ensure both `long` and `long long` 64-bit typedef bases are accepted on AArch64. It defines valid vector types, then negative tests for wrong attribute arity, non-integer constant arguments, invalid element types, and invalid total vector sizes.

Dependencies/integration: no `<arm_neon.h>` include; this is a lower-level parser/Sema test for attribute semantics. Multiple RUN lines cover `aarch64`, `arm64`, and `arm64_32`.

Risks/study notes: this file documents the contract of Clang’s builtin vector attributes more directly than ACLE headers do. A key rule is total vector size must be exactly 64 or 128 bits.

## `sources/llvm-project/clang/test/Sema/aarch64-neon-without-target-feature.cpp`
Purpose: ensures NEON intrinsics diagnose correctly when optional features are enabled but `+neon` itself is absent.

Important symbols/configuration: compile line enables `+dotprod`, `+fullfp16`, `+fp16fml`, `+i8mm`, and `+bf16` but not `+neon`. The `undefined` function checks that most calls fail with `requires target feature 'neon'`, while some builtin helpers report combined requirements like `bf16,neon`.

Dependencies/integration: `<arm_neon.h>` under C++. It verifies that higher-level architectural extensions do not silently imply NEON in the frontend’s availability model.

Risks/study notes: this is a subtle gating test; regressions here would blur feature dependencies and produce misleading diagnostics. The file is also useful for seeing which APIs are wrapper-gated versus builtin-gated.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-attrs-openmp-captured-region.c`
Purpose: tests incompatibility between SME streaming/ZA/ZT0 function attributes and OpenMP constructs that create captured regions.

Important symbols/configuration: functions annotated with `__arm_streaming`, `__arm_locally_streaming`, `__arm_inout("za")`, `__arm_new("za")`, `__arm_inout("zt0")`, and `__arm_new("zt0")` all use `#pragma omp parallel for` and expect diagnostics. Separate “okay” cases use `#pragma omp unroll full`, which does not create a captured region.

Dependencies/integration: depends on `-fopenmp` plus `+sme` and `+sme2`. Dual C/C++ RUN lines verify both diagnostic spellings.

Risks/study notes: this is a policy test for semantic restrictions, not codegen. The distinction between OpenMP directives that do and do not synthesize captured regions is the main study point.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-attrs-without-sve.cpp`
Purpose: verifies interaction between SME streaming attributes and SVE vector-type legality when SVE is not enabled for general non-streaming use.

Important symbols/configuration: includes `<arm_sme.h>` and uses `svint32_t` inside streaming and non-streaming functions. Expected failures are attached to uses in non-streaming contexts, including lambda captures/returns. Comments document a previously confusing diagnostic involving capture addresses.

Dependencies/integration: compiled with `+sme` only, not `+sve`. It exercises the rule that SVE types are allowed in streaming functions but rejected in non-streaming ones.

Risks/study notes: lambda capture behavior is nuanced. The `FIXME` on returning `&a` shows an acknowledged over-restriction, so this file also acts as a marker for known frontend limitations.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-func-attrs-without-target-feature.cpp`
Purpose: checks that SME function attributes and calls require the underlying `sme`/`sme2` target features unless a per-function `target(...)` attribute supplies them.

Important symbols/configuration: negative definitions use `__arm_streaming`, `__arm_inout("za")`, `__arm_new("za")`, `__arm_locally_streaming`, and `__arm_inout("zt0")`; matching positive cases add `__attribute__((target("sme")))` or `target("sme2")`. It also tests call-site diagnostics through plain functions, function pointers, global initialization, and lambdas.

Dependencies/integration: no global `+sme` in the RUN line. The file validates both declaration-time and call-time gating.

Risks/study notes: function declarations are allowed without codegen, but definitions and calls are not. `zt0` requiring `sme2` rather than `sme` is a key distinction.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-func-attrs.c`
Purpose: comprehensive Sema test for SME function attributes, state-sharing attributes, compatibility rules, redeclarations, function-pointer conversions, C++ propagation, and VL-dependent warnings.

Important symbols/configuration: valid attributes include `__arm_streaming`, `__arm_streaming_compatible`, `__arm_locally_streaming`, `__arm_new`, `__arm_in`, `__arm_out`, `__arm_inout`, `__arm_preserves`, and `__arm_agnostic("sme_za_state")`. Negative sections cover incompatible combinations, invalid attribute arguments, missing states, conflicting state ownership, incorrect function pointer conversions, override mismatches, and unimplemented spill/fill scenarios. Later sections test VL-dependent `__SVInt8_t` arguments/returns across streaming-mode transitions and expect warnings.

Dependencies/integration: compiled with `+sme`, `+sme2`, `+sve`, `+bf16`, and `-Waarch64-sme-attributes`; dual C/C++ verification. This is a central integration test tying attribute syntax, type system effects, call rules, and diagnostics together.

Risks/study notes: this file encodes a large part of Clang’s SME frontend contract. The template and overload sections are especially important because they verify that SME attributes are type identity, not just decoration.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_imm.cpp`
Purpose: validates constant-immediate requirements and range checking for SME ACLE intrinsics that index ZA slices, tiles, or masks.

Important symbols/configuration: `SVE_ACLE_FUNC` abstracts overloaded and non-overloaded naming. Test functions cover exact ranges `[0,0]`, `[0,1]`, `[0,3]`, `[0,7]`, `[0,15]`, and `[0,255]` via intrinsics such as `svld1_*_za*`, `svst1_*_za*`, `svread_*_za*`, `svwrite_*_za*`, `svaddha_za*`, `svmopa_za*`, and `svzero_mask_za`. `test_constant` verifies non-constant expressions trigger “must be a constant integer”.

Dependencies/integration: `<arm_sme.h>`, `+sme`, `+sve`, streaming mode, and `__arm_inout("za")`. It exercises ACLE wrapper diagnostics rather than backend lowering.

Risks/study notes: unsigned constant formatting means `-1` appears as `18446744073709551615` in diagnostics; tests intentionally lock that in. The macro indirection means both overloaded and non-overloaded ACLE spellings share one test body.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_target.c`
Purpose: checks target-feature gating and streaming-mode requirements for SME intrinsics.

Important symbols/configuration: positive cases use `__attribute__((target("sme")))`, `target("arch=armv8-a+sme")`, and `target("+sme")` on streaming `__arm_inout("za")` functions calling `svld1_hor_za8`, `svld1_hor_vnum_za32`, and `svst1_ver_za16`. The negative `undefined` function has `target("+sme")` and ZA state but is not streaming; `svst1_ver_vnum_za64` must fail with “builtin can only be called from a streaming function”.

Dependencies/integration: includes `<arm_sme.h>` but global RUN line enables only `+sve`. The file proves per-function target attributes are sufficient for SME intrinsics, but streaming semantics are independently enforced.

Risks/study notes: useful for separating “feature enabled” from “legal calling context”. ZA state alone is not enough; the function must also be streaming for these intrinsics.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_zero.c`
Purpose: minimal argument-count and constant-immediate validation for ZA zeroing intrinsics.

Important symbols/configuration: `svzero_za()` is a no-argument intrinsic; passing either `0` or a variable `m` must produce “too many arguments”. `svzero_mask_za(m)` requires a constant integer.

Dependencies/integration: `<arm_sme.h>` with `+sme` and `+sve`. This file isolates a tiny API surface that would be noisy inside broader SME tests.

Risks/study notes: small but high-signal regression guard for wrapper prototypes and immediate constraints.

## `sources/llvm-project/clang/test/Sema/aarch64-sme-streaming-nonstreaming-vl-checks.c`
Purpose: tests diagnostics for passing or returning VL-dependent SVE values across streaming/non-streaming boundaries, with and without explicit vscale mismatches.

Important symbols/configuration: two RUN modes use different `-verify` prefixes. Without vscale flags, mismatches produce warnings about possible UB at runtime. With explicit `-mvscale-min/max` and `-mvscale-streaming-min/max`, the same cases become hard errors for streaming vs non-streaming callers and specialized warnings for streaming-compatible callers.

Dependencies/integration: depends on SME/SVE attributes but only declarations of the called functions are present. It validates diagnostic severity and wording changes driven by compile-time vector-length knowledge.

Risks/study notes: this file captures policy evolution around VL-dependent ABI hazards. Streaming-compatible functions are treated specially because their mode at call time can vary.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_add_sub_za16.c`
Purpose: verifies SME2 ZA16 add/sub intrinsics reject calls when required subfeatures are missing.

Important symbols/configuration: `test_features` calls `svadd_za16_*` and `svsub_za16_*` on `f16` and `bf16` vector-group forms. Expected diagnostics distinguish `sme-f16f16|sme-f8f16` for FP16 operations from `sme-b16b16` for BF16 operations.

Dependencies/integration: includes `<arm_sme.h>` but RUN line enables only `+sme`, not `+sme2` or the required arithmetic subfeatures. It is a feature-gating test for newer SME2-style APIs.

Risks/study notes: the exact required-feature strings matter; this file checks not just failure, but correct dependency decomposition.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_b16b16.cpp`
Purpose: tests that SME2 BF16 scalar/vector clamp/min/max families are gated on `sve-b16b16`.

Important symbols/configuration: `test_b16b16` calls `svclamp_single_bf16_x2/x4`, `svmax*`, `svmaxnm*`, `svmin*`, and `svminnm*` on `svbfloat16_t`, `svbfloat16x2_t`, and `svbfloat16x4_t`. Every call expects `needs target feature sme,sme2,sve-b16b16`.

Dependencies/integration: compile line enables `+bf16`, `+sme`, `+sme2` but not `+sve-b16b16`, so the missing piece is isolated.

Risks/study notes: this file shows BF16 support is split: base `bf16` is insufficient for these SVE/SME2 operations.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fmlas16.c`
Purpose: tests feature gating and lane-immediate range checking for SME/SME2 ZA16 multiply-add/subtract operations on FP16 and BF16.

Important symbols/configuration: `test_features_f16f16` covers `svmla*`/`svmls*` single, vector, and lane forms for `f16` and `bf16`, expecting missing-feature diagnostics (`sme-f16f16` or `sme-b16b16`). `test_imm` separately verifies lane immediates are constrained to `[0,7]`.

Dependencies/integration: `<arm_sme.h>`, streaming ZA function, RUN line only has `+sme`, so all subfeature-gated calls fail. The file combines feature gating with immediate-range testing in one place.

Risks/study notes: lane-bound tests are independent of feature gating intent, so if subfeature availability changes, the immediate tests may need separation to keep coverage precise.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fp8_fdot.c`
Purpose: validates gating and lane-immediate ranges for SME FP8 dot-product intrinsics that accumulate into ZA16/ZA32.

Important symbols/configuration: `test_features` covers `svdot_lane_*`, `svdot_single_*`, and `svdot_*` with `svmfloat8_t`, `svmfloat8x2_t`, `svmfloat8x4_t`, and `fpmr`. Expected features are `sme-f8f32` or `sme-f8f16`. `test_imm` checks lane bounds `[0,3]` for ZA32 variants and `[0,7]` for ZA16 variants.

Dependencies/integration: includes `<arm_sme.h>` and enables `+sme +sme2`, but intentionally omits FP8 arithmetic subfeatures.

Risks/study notes: this file is a concise map of the FP8 dot-product API split by accumulator precision.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_fp8_fvdot.c`
Purpose: checks feature gating and immediate validation for vector FP8 dot-product variants `svvdot*`.

Important symbols/configuration: `test_features` calls `svvdot_lane_za16_mf8_vg1x2_fpm`, `svvdotb_lane_za32_mf8_vg1x4_fpm`, and `svvdott_lane_za32_mf8_vg1x4_fpm`, expecting `sme-f8f16` or `sme-f8f32`. `test_imm` validates `[0,7]` for ZA16 lanes and `[0,3]` for ZA32 bottom/top variants.

Dependencies/integration: same header and target setup as the previous FP8 file. It complements scalar-dot coverage with vector-dot specific spellings.

Risks/study notes: bottom/top ZA32 forms share the same lane range, which is worth remembering when studying the API surface.
