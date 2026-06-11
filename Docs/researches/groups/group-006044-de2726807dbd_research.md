## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_imm.cpp`
- Purpose: negative Sema coverage for SME2 ACLE intrinsics that require immediate operands in tightly bounded ranges.
- Key symbols/config: `RUN` enables `+bf16 +sve +sme +sve2 +sme2` plus subfeatures `+sme-i16i64 +sme-f64f64 +sme-lutv2`; functions use streaming attributes and ZA/ZT state qualifiers like `__arm_in("za")`, `__arm_inout("zt0")`.
- Coverage: tile-range checks for `svread_*`/`svwrite_*`, outer-product intrinsics (`svmopa*`, `svbmopa*`), `svldr_zt`/`svstr_zt`, LUTI lane forms, BF16 lane FMAs, long multiply-add/subtract, vertical dot, `svdot_lane_*`, and ZT write helpers.
- Integration role: validates Clang’s ACLE builtin tables for immediate-range diagnostics across many SME2 families, especially ZA slice selection and lane-index constraints.
- Risks/study notes: highly table-driven and repetitive, so spec or header churn can leave gaps or stale ranges; note the distinct ranges by element width/grouping, and that negative literals diagnose as large unsigned values in some tests elsewhere but here most cases use positive out-of-range constants.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_mopa_nonwide.c`
- Purpose: checks non-wide SME2 MOPA/MOPS BF16/F16 intrinsics for missing-feature diagnostics and tile immediate validation.
- Key symbols/config: `RUN` only enables `+sme`, intentionally omitting `sme-b16b16` and `sme-f16f16`; intrinsics under test are `svmopa_za16_*_m` and `svmops_za16_*_m`.
- Dependencies: `<arm_sme.h>` plus streaming/ZA function attributes.
- Integration role: proves Clang gates these builtins on the exact feature set and enforces `za16` tile index range `[0,1]`.
- Risks/study notes: the `-1` cases intentionally surface as `18446744073709551615`, so diagnostics depend on unsigned immediate normalization.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_tmop.cpp`
- Purpose: negative diagnostics for SME2 TMOP lane intrinsics, covering both feature requirements and immediate ranges.
- Key symbols/config: `RUN` enables `+sme +sme2` but omits `sme-tmop` and optional subfeatures like `sme-f16f16`, `sme-b16b16`, `sme-f8f16`, `sme-f8f32`; uses `fpm_t` and `svmfloat8*_t`.
- Coverage: `svtmopa_lane_*` variants for signed/unsigned integer, F16/F32/BF16, and MF8+FPM forms; tests both lane index and ZA tile index.
- Integration role: exercises Clang’s feature matrix for newer matrix/tile multiply intrinsics, not just generic SME2 enablement.
- Risks/study notes: tile range differs by accumulator width (`za16` uses `[0,1]`, many `za32` forms use `[0,3]`); this file is a good map of per-intrinsic feature bundles.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p1-diagnostics.c`
- Purpose: smoke test that enabling `+sme2p1` with `<arm_sme.h>` produces no diagnostics.
- Key symbols/config: `RUN` enables `+bf16 +sme +sme2 +sme2p1`; the body is trivial and marked `// expected-no-diagnostics`.
- Integration role: catches header/parser regressions for feature introduction before deeper intrinsic tests run.
- Risks/study notes: minimal semantic coverage; useful mainly as a sentinel for target-feature plumbing.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p1-intrinsics/acle_sme2p1_imm.cpp`
- Purpose: immediate-range diagnostics for SME2.1 `svreadz_hor_*` tile-to-vector intrinsics.
- Key symbols/config: `RUN` enables `+sme +sme2p1 +bf16`; all cases use `-1` to force unsigned wrap diagnostics.
- Coverage: tile index validation across `za8`, `za16`, `za32`, `za64`, and multiple `za128` typed forms including `bf16`.
- Integration role: verifies new SME2.1 read-zero intrinsics were added with correct per-tile bounds in Clang’s builtin metadata.
- Risks/study notes: only horizontal single-vector read forms are visible here; no slice-range or feature-negative cases.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p2-instrinsics/acle_sme2p2_fp8_imm.cpp`
- Purpose: SME2.2 FP8 MOP4 immediate-range diagnostics.
- Key symbols/config: `RUN` enables `+sme +sme2p2 +sme-mop4 +sme-f8f32 +sme-f8f16`; tests `svmop4a_*_mf8_mf8_fpm` across 1x1/1x2/2x1/2x2 shapes.
- Dependencies: `<arm_sme.h>`, `svmfloat8_t`, `svmfloat8x2_t`, `fpm_t`.
- Integration role: ensures FP8 MOP4 ACLE entries are wired with correct ZA tile bounds for `za16` (`[0,1]`) and `za32` (`[0,3]`).
- Risks/study notes: only additive `mop4a` forms appear; subtractive or feature-negative coverage must live elsewhere.

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p2-instrinsics/acle_sme2p2_imm.cpp`
- Purpose: broad immediate-range test matrix for SME2.2 MOP4 intrinsics over integer, floating, BF16, and multiple operand packings.
- Key symbols/config: `RUN` enables `+sme +sme2p2 +sme-mop4` plus datatype subfeatures `+sme-f16f16 +sme-i16i64 +sme-b16b16 +sme-f64f64`.
- Coverage: `svmop4a_*` and `svmop4s_*` over 1x1, 1x2, 2x1, 2x2 shapes and many type combinations; every case passes `-1` for ZA tile selection.
- Integration role: acts as a dense ABI-facing check that Clang’s generated builtin signatures/ranges for the MOP4 family are complete and type-specific.
- Risks/study notes: very repetitive, so omissions are easy to miss; note width-dependent ranges: many `za32` forms allow `[0,3]`, `za64` `[0,7]`, and `za16` `[0,1]`.

## `sources/llvm-project/clang/test/Sema/aarch64-special-register.c`
- Purpose: semantic validation for AArch64 special-register builtins `__builtin_arm_{w,r}sr*`.
- Key symbols/config: no headers; tests string-literal requirement, named-register aliases, numeric encodings like `"0:1:2:3:4"`, invalid encodings, and constant/range requirements for specific PSTATE-like writes (`spsel`, `daifclr`, `allint`, `pm`).
- Coverage: write/read, pointer, 64-bit, and 128-bit forms; includes normalization equivalence comments for `"ICC_CTLR_EL3"`, `"s3_6_c12_c12_4"`, and `"3:6:12:12:4"`.
- Integration role: checks frontend parsing/validation of sysreg operands before codegen, including builtin-specific immediate constraints.
- Risks/study notes: this is a frontend contract file, so diagnostics are tightly coupled to register parser rules; the `wsr64_4` body oddly calls `__builtin_arm_wsr` rather than `wsr64`, which is intentional only if testing shared diagnostics rather than width-specific behavior.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-alias-attribute.c`
- Purpose: verifies `__clang_arm_builtin_alias` accepts an SVE builtin alias on an inline declaration in OpenMP target-device mode.
- Key symbols/config: `RUN` uses `-target-feature +sve -fopenmp-is-target-device -fopenmp`; the declaration aliases to `__builtin_sve_svabd_n_f64_m`.
- Integration role: ensures attribute parsing/name resolution works for AArch64 SVE builtins in device compilation contexts.
- Risks/study notes: tiny smoke test only; it does not exercise call lowering or overload behavior.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-enums.c`
- Purpose: confirms SVE ACLE enum names are real enums, not typedef aliases that would collide with user typedefs.
- Key symbols/config: user defines `typedef struct { float f; } svpattern;` and `svprfop` before including `<arm_sve.h>`, then uses `enum svpattern`/`enum svprfop` with ACLE constants.
- Integration role: protects header ABI/source compatibility for the enum declarations in `arm_sve.h`.
- Risks/study notes: the test is about C name spaces; it would fail if the header exposed typedefs instead of enums.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-explicit-casts-fixed-size.c`
- Purpose: validates explicit casts between sizeless SVE vectors and fixed-size SVE vectors created with `arm_sve_vector_bits`.
- Key symbols/config: multiple `RUN` lines vary `-mvscale-min/max`; `FIXED_ATTR` uses `__ARM_FEATURE_SVE_BITS`; macros generate cast functions between fixed and sizeless `svfloat*`/`svint*` types.
- Dependencies: `<arm_sve.h>`, `-flax-vector-conversions=none`, freestanding mode.
- Integration role: checks the frontend allows explicit VLST<->VLAT casts regardless of lane size, across several fixed vector lengths.
- Risks/study notes: explicit casts only; implicit-conversion policy is covered separately in lax-conversion tests.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_neon_sve_bridge.cpp`
- Purpose: tests guarded inclusion of `arm_neon_sve_bridge.h` and use of a bridge intrinsic under a per-function target attribute.
- Key symbols/config: inclusion is gated by `__ARM_NEON_SVE_BRIDGE`; `foo` is `__attribute__((target("+sve")))` and calls `svget_neonq_u32`.
- Integration role: ensures bridge macros/header surface and target attribute handling cooperate without whole-TU SVE enablement.
- Risks/study notes: only one bridge intrinsic is covered; the file assumes the macro is defined appropriately by the compiler environment.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_bf16.cpp`
- Purpose: feature-gating test for SVE/SME BF16 intrinsics, including a positive path with `target("bf16")` and negative diagnostics without BF16.
- Key symbols/config: dual `RUN` lines for `+sve` and `+sme`; `MODE_ATTR` becomes `__arm_streaming` under SME; positive cases cover `svbfdot*`, `svbfmlalb*`, `svbfmlalt*`, BF16 conversions, and `svcvtnt_*`.
- Integration role: verifies Clang accepts the same ACLE surface when either `(sve,bf16)` or `(sme,bf16)` is active and diagnoses otherwise.
- Risks/study notes: `svcvtnt_bf16_f32_x` is noted as a macro expanding to `_m`, so failures pin to the underlying builtin name.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_bf16_non_streaming_only.cpp`
- Purpose: enforces that `svbfmmla_f32` is both BF16-gated and restricted to non-streaming mode.
- Key symbols/config: positive non-streaming function uses `target("bf16")`; negative cases omit BF16 or use `target("sme,bf16")` plus `__arm_streaming`.
- Integration role: distinguishes ordinary feature gating from call-context restrictions in the ACLE frontend.
- Risks/study notes: useful for studying intrinsics that are available for a target but still illegal in streaming mode.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_compact.cpp`
- Purpose: checks `svcompact` availability differs between plain SVE and SME streaming mode with `sme2p2`.
- Key symbols/config: one `RUN` with `+sve`, one with `+sme`; positive function adds `target("sme2p2")` and is streaming; negative function is also streaming but lacks that feature.
- Integration role: validates composite feature rule in diagnostics: allowed with `(sve)` or `(sme, sme2p2)`.
- Risks/study notes: compact but important because it encodes a nontrivial disjunction rather than a simple single-feature requirement.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm.cpp`
- Purpose: comprehensive SVE immediate-operand diagnostics test, including overloaded and non-overloaded ACLE spellings.
- Key symbols/config: `SVE_ACLE_FUNC` macro abstracts the two naming modes; `RUN` repeats with and without `SVE_OVERLOADED_FORMS`.
- Coverage: range checks for `svext`, `svget{2,3,4}`, `svset{2,3,4}`, `svtmad`, prefetch ops (`svprf*`), saturating inc/dec families, constant-integer enforcement, arity notes for zero-arg intrinsics, and enum type checking between `svpattern` and `svprfop`.
- Integration role: central regression suite for Clang’s immediate-argument validator on classic SVE intrinsics and macro overload plumbing.
- Risks/study notes: many diagnostics are regex-based to tolerate wrapped negative values; this file is a good index of which immediates are semantic enums versus raw integers.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_lane.cpp`
- Purpose: tests lane-index diagnostics for SVE lane intrinsics.
- Key symbols/config: same overloaded/non-overloaded macro pattern as other ACLE tests.
- Coverage: `svmla_lane`, `svmul_lane`, `svcmla_lane`, and `svdot_lane` across F16/F32/F64 and integer dot-product forms with expected bounds `[0,7]`, `[0,3]`, or `[0,1]`.
- Integration role: isolates lane-immediate validation from broader intrinsic coverage.
- Risks/study notes: rotation argument validation for `svcmla_lane` is not here; that is split into the rotation-specific file.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_n.cpp`
- Purpose: negative tests for immediates in `_n_` scalar-immediate SVE forms and scalar saturating inc/dec builtins.
- Key symbols/config: overloaded/non-overloaded macro setup; functions group ranges `[1,8]`, `[1,16]`, `[1,32]`, `[1,64]`.
- Coverage: `svasrd_n_*_{x,z,m}` plus many `svqdec*`/`svqinc*` and `_pat` variants over signed/unsigned 32- and 64-bit scalar forms.
- Integration role: validates the frontend’s scalar-immediate constraints, distinct from vector/lane immediates.
- Risks/study notes: dense repetition makes it useful as a reference for legal shift-count and saturation-step ranges.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_rotation.cpp`
- Purpose: validates special rotation-constant diagnostics for complex arithmetic intrinsics.
- Key symbols/config: overloaded/non-overloaded ACLE naming support.
- Coverage: `svcadd_*` must use `90` or `270`; `svcmla_*` and `svcmla_lane_*` must use `0`, `90`, `180`, or `270`.
- Integration role: covers non-range immediate validation where only specific discrete constants are legal.
- Risks/study notes: complements generic range tests; useful for studying Clang’s custom semantic checks beyond table min/max bounds.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_target.cpp`
- Purpose: positive test that per-function target attributes unlock the right SVE/SVE2-family intrinsics even when TU defaults only include Neon.
- Key symbols/config: `RUN` uses `-target-feature +neon`; functions are individually annotated with `target("sve")`, `target("sve,bf16")`, `target("sve2")`, and `target("sve2-sha3")`.
- Coverage: `svzip2`, `svbfdot_n_f32`, `svlogb_f16_z`, and `svrax1_s64`.
- Integration role: validates target multiversioning-style attribute gating for ACLE builtins.
- Risks/study notes: despite the name `test_f16`, the interesting part is that `svlogb_f16_z` is accepted under `sve2`; no negative cases here.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/big_endian.cpp`
- Purpose: ensures including `<arm_sve.h>` on big-endian AArch64 is rejected.
- Key symbols/config: `RUN` uses `-triple aarch64_be-none-linux-gnu`; file-level expected error says big endian is unsupported.
- Integration role: header guard/regression test for unsupported ABI mode.
- Risks/study notes: this is a policy test, not a semantic intrinsic test.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-lax-vector-conversions.c`
- Purpose: checks how `-flax-vector-conversions` affects implicit conversions among fixed-size SVE vectors, GNU vectors, and sizeless SVE vectors.
- Key symbols/config: three `RUN` modes (`none`, `integer`, `all`); defines both `arm_sve_vector_bits` and `vector_size` fixed vector typedefs.
- Coverage: integer-vector conversions succeed only under `integer`/`all`; float/integer-cross-kind conversions succeed only under `all`; expected diagnostics are partitioned with verify prefixes.
- Integration role: guards frontend conversion rules that matter for ABI-sensitive mixing of fixed and sizeless vector types.
- Risks/study notes: explicit casts are not tested here; this file is about implicit assignment semantics under compiler flags.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-types.c`
- Purpose: verifies core SVE builtin types are sizeless and reject `sizeof` and `__alignof__`.
- Key symbols/config: covers `__SVInt*`, `__SVUint*`, `__SVFloat*`, `__SVBfloat16_t`, `__SVMfloat8_t`, and `__SVBool_t`; `RUN` enables `+sve,+bf16`.
- Integration role: fundamental type-system regression test for Clang’s SVE type model.
- Risks/study notes: even the “expected” alignments in the array predicates are irrelevant because the operators themselves must fail; good reference for which raw builtin type names exist.

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-arith-ops.c`
- Purpose: exhaustive negative test for C arithmetic operators on incompatible SVE vector types and vector/nonvector combinations.
- Key symbols/config: includes `<arm_sve.h>` and defines `struct S`; functions `add`, `sub`, `mul`, `div`, `mod` enumerate invalid pairings across `svint*`, `svuint*`, `svfloat*`, and `svbool_t`.
- Coverage: mismatched lane-count diagnostics, invalid scalar/vector mixing, truncation-causing implicit conversions between same-lane float/int vectors, and a couple scalar-literal addition cases (`svi8`, `svi8_128`) showing error vs warning behavior.
- Integration role: stress-tests Clang’s generic vector arithmetic semantics as applied to sizeless SVE types, not ACLE intrinsics specifically.
- Risks/study notes: the file is intentionally huge and redundant to pin exact diagnostic classes; it is a strong reference for when Clang reports “different number of elements” versus “implicit conversion would cause truncation” versus plain invalid operands.
