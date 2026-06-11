## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtmv_v_t.c`
- Purpose: CodeGen test for non-overloaded `__riscv_sf_vtmv_v_t_*` intrinsics that materialize RVV vectors from a tile/transpose source selector `tss`.
- Important symbols/config: One wrapper per lane type (`bf16m8`, `f16m8`, `f32m8`, `f64m8`, signed/unsigned integer `m8`). `RUN` enables `+xsfmmbase`, `+zvfhmin`, `+zvfbfmin`, `+zve64d`; `FileCheck` matches the exact `llvm.riscv.sf.vtmv.v.t.*` intrinsic and scalable vector shape.
- Dependencies/integration: Depends on `<sifive_vector.h>` exposing typed builtin names; validates Clang builtin lowering into LLVM RISC-V SiFive intrinsics for matrix/tile-vector movement.
- Risks/study notes: Signed and unsigned cases intentionally lower to the same LLVM vector element type where bit-patterns match; regressions here are mostly mangling/type-selection mistakes or missing feature gating for bf16/f16/f64 coverage.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vtzero_t.c`
- Purpose: Verifies non-overloaded tile-zeroing builtins lower to `llvm.riscv.sf.vtzero.t.i64`.
- Important symbols/config: Wrappers vary only by encoded element width and matrix width suffixes (`e8w1`, `e8w2`, `e8w4`, `e16w1`, `e16w2`, `e16w4`, `e32w1`, `e32w2`, `e64w1`). The first argument is always literal `0`; checks assert backend-immediate pairs like `(3,1)`, `(4,2)`, `(6,1)`.
- Dependencies/integration: Requires `+xsfmmbase` and `+zve64x`. This is mostly testing header builtin definitions and constant encoding into the LLVM intrinsic call.
- Risks/study notes: Coverage is encoding-oriented, not semantic. If header macros change immediate mapping, this file should fail quickly.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e4m3_e4m3.c`
- Purpose: Checks overloaded FP8-style matrix-multiply builtin lowering for `e4m3 x e4m3`.
- Important symbols/config: Single wrapper `__riscv_sf_mm_e4m3_e4m3(0, vs2, vs1, tm, tn, tk)` with `vuint8m8_t` operands; `RUN` needs `+xsfmm32a8f`. LLVM target is `llvm.riscv.sf.mm.e4m3.e4m3.i64.nxv64i8`.
- Dependencies/integration: Uses `<sifive_vector.h>` overloaded interface; validates that byte-vector carrier types map to the FP8 matrix-multiply intrinsic.
- Risks/study notes: The test is sensitive to operand order and immediate width `4`; it does not validate numeric FP8 semantics, only ABI/lowering.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e4m3_e5m2.c`
- Purpose: Same matrix-multiply lowering check, but mixed FP8 formats `e4m3 x e5m2`.
- Important symbols/config: Wrapper calls `__riscv_sf_mm_e4m3_e5m2`; LLVM symbol must be `llvm.riscv.sf.mm.e4m3.e5m2.i64.nxv64i8` with width immediate `4`.
- Dependencies/integration: Depends on `+xsfmm32a8f` and overloaded declaration resolution from the header.
- Risks/study notes: Useful for catching wrong intrinsic name selection when only the exponent/mantissa format pair changes.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e5m2_e4m3.c`
- Purpose: Mirrors the prior test for the reversed mixed FP8 format pair `e5m2 x e4m3`.
- Important symbols/config: Expects `llvm.riscv.sf.mm.e5m2.e4m3.i64.nxv64i8`; otherwise structure is identical.
- Dependencies/integration: Same overloaded header path and `+xsfmm32a8f` feature dependency.
- Risks/study notes: Operand format order is part of the intrinsic name; this file guards against collapsing both mixed-format variants into one lowering.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_e5m2_e5m2.c`
- Purpose: Checks overloaded matrix-multiply lowering for `e5m2 x e5m2`.
- Important symbols/config: Expects `llvm.riscv.sf.mm.e5m2.e5m2.i64.nxv64i8` with byte-vector operands and width immediate `4`.
- Dependencies/integration: Same SiFive matrix-multiply path as other FP8 files.
- Risks/study notes: Together with the three adjacent files, this forms a minimal name-resolution matrix for FP8 format combinations.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_f_f.c`
- Purpose: Tests floating-point matrix-multiply overloads across f16/f32/f64 element sizes.
- Important symbols/config: `__riscv_sf_mm_f_f_w2` for `f16m8`, `__riscv_sf_mm_f_f_w1` for `f32m8` and `f64m8`; features combine `+xsfmm32a16f`, `+xsfmm32a32f`, `+xsfmm64a64f`, plus RVV float support. Checks target `llvm.riscv.sf.mm.f.f.i64.nxv{32f16,16f32,8f64}`.
- Dependencies/integration: Bridges overloaded header forms to width-specific LLVM intrinsics; shows that the width suffix is chosen per element size.
- Risks/study notes: Good reference for how scalable vector length changes with element width at the same `m8` LMUL.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_s_s.c`
- Purpose: Verifies signed-by-signed integer matrix-multiply lowering.
- Important symbols/config: Wrapper uses `vint8m8_t` for both operands and lowers to `llvm.riscv.sf.mm.s.s.i64.nxv64i8.nxv64i8` with width immediate `4`.
- Dependencies/integration: Needs `+xsfmm32a8i`; tests overloaded dispatch based on signed element type.
- Risks/study notes: The duplicated `nxv64i8` fragments in the LLVM name make this a good place to catch signature/mangling drift.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_s_u.c`
- Purpose: Verifies mixed signed/unsigned integer matrix-multiply lowering.
- Important symbols/config: `vint8m8_t` × `vuint8m8_t` lowers to `llvm.riscv.sf.mm.s.u.i64.nxv64i8.nxv64i8`.
- Dependencies/integration: Same `+xsfmm32a8i` dependency; overloaded resolution is driven by C type signedness.
- Risks/study notes: Since the carrier LLVM vector type is still `i8`, this file specifically guards C front-end type-based intrinsic selection.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_u_s.c`
- Purpose: Verifies unsigned-by-signed integer matrix-multiply lowering.
- Important symbols/config: `vuint8m8_t` × `vint8m8_t` must map to `llvm.riscv.sf.mm.u.s.i64.nxv64i8.nxv64i8`.
- Dependencies/integration: Same integer matrix-multiply feature path as neighboring files.
- Risks/study notes: Completes the signedness permutation set; failures here usually mean overload ambiguity or swapped operand interpretation.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_u_u.c`
- Purpose: Verifies unsigned-by-unsigned integer matrix-multiply lowering.
- Important symbols/config: Both operands are `vuint8m8_t`; expected LLVM name is `llvm.riscv.sf.mm.u.u.i64.nxv64i8.nxv64i8`.
- Dependencies/integration: Same `+xsfmm32a8i` path and overloaded header dependency.
- Risks/study notes: Together with the prior three files, this checks that signedness is preserved only in intrinsic naming, not in the raw LLVM element type.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_16.c`
- Purpose: Tests overloaded non-policy vector exponential builtin for 16-bit floats, both unmasked and masked.
- Important symbols/config: Unmasked wrappers call `__riscv_sf_vfexp(vs2, vl)` for `f16mf4` through `f16m8`; masked wrappers call `__riscv_sf_vfexp(vm, vs2, vl)` and expect `llvm.riscv.sf.vfexp.mask.*` with mask-policy immediate `3`. Unmasked forms pass `poison` passthrough.
- Dependencies/integration: Requires `+xsfvfexp16e`, `+zve64x`, `+zvfh`. Demonstrates overloaded dispatch on both vector type and presence of mask argument.
- Risks/study notes: Bool mask type must track LMUL (`vbool64_t` down to `vbool2_t`); mismatches here are a common RVV frontend regression class.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_32.c`
- Purpose: Same as the 16-bit file but for 32-bit floating-point vectors.
- Important symbols/config: Covers `f32mf2` through `f32m8`, masked and unmasked; requires `+xsfvfexp32e` and `+zve32f`. Checks `llvm.riscv.sf.vfexp.*nxv{1,2,4,8,16}f32`.
- Dependencies/integration: Confirms overloaded resolution across RVV scalable vector shapes for single-precision.
- Risks/study notes: Mask-policy immediate stays `3` in non-policy masked forms; that constant is a useful contrast with policy files later.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexp_v_bf.c`
- Purpose: Non-policy overloaded vector exponential tests for bfloat16 vectors.
- Important symbols/config: Uses `vbfloat16*` types from `mf4` to `m8`, masked and unmasked; feature set adds `+zvfbfmin` and `+xsfvfbfexp16e`. LLVM targets are `llvm.riscv.sf.vfexp.*bf16`.
- Dependencies/integration: Validates bf16-specific builtin exposure in `<sifive_vector.h>` and correct lowering path distinct from plain f16.
- Risks/study notes: This is a type-system test more than an arithmetic one; bf16 enablement bugs often show up as missing builtin declarations or wrong feature gating.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexpa_v.c`
- Purpose: Tests overloaded non-policy `sf_vfexpa` lowering for half and float vectors.
- Important symbols/config: Unmasked and masked wrappers for `f16mf4..m8` and `f32mf2..m8`; masked calls check `llvm.riscv.sf.vfexpa.mask.*` with policy immediate `3`.
- Dependencies/integration: Requires `+xsfvfexpa` with `+zve64f` and `+zvfh`; demonstrates one intrinsic family spanning two element sizes under one extension flag.
- Risks/study notes: Good comparison point against `sf_vfexp` files: same passthrough/mask structure, different intrinsic family name.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vfexpa_v_64.c`
- Purpose: Extends `sf_vfexpa` coverage to f64 vectors.
- Important symbols/config: Covers `f64m1`, `m2`, `m4`, `m8`, masked and unmasked; feature gate is `+xsfvfexpa64e`. Checks scalable shapes `nxv1f64` through `nxv8f64`.
- Dependencies/integration: Validates that 64-bit support is exposed through a separate feature bit but the same overloaded API pattern.
- Risks/study notes: This file is narrow but important because f64 support often diverges in both target feature plumbing and intrinsic naming.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte16.c`
- Purpose: Tests overloaded 16-bit tile-load/store-like entry point `sf_vlte16` for multiple scalar pointee types.
- Important symbols/config: Same builtin name is called with `__bf16*`, `_Float16*`, `int16_t*`, and `uint16_t*`; all must lower to `llvm.riscv.sf.vlte16.i64`.
- Dependencies/integration: Needs `+xsfmmbase`, plus bf16/f16 support for the floating variants. This validates pointer-type overloading in the header rather than distinct LLVM typing.
- Risks/study notes: Since LLVM IR sees only `ptr`, type differentiation happens entirely in the frontend; failures would likely come from missing overloads or feature restrictions, not IR signature changes.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte32.c`
- Purpose: Overloaded load-entry tests for 32-bit base element size.
- Important symbols/config: Uses `float*`, `int32_t*`, `uint32_t*`; all lower to `llvm.riscv.sf.vlte32.i64`.
- Dependencies/integration: Depends only on `+xsfmmbase`.
- Risks/study notes: Confirms the API is width-based, not signedness-based, once it reaches LLVM.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte64.c`
- Purpose: Same load-entry coverage for 64-bit base element size.
- Important symbols/config: Covers `double*`, `int64_t*`, `uint64_t*`; all map to `llvm.riscv.sf.vlte64.i64`.
- Dependencies/integration: Again depends on `+xsfmmbase`; floating-point feature flags are not requested here despite `double*`, so the builtin interface itself appears width-driven at CodeGen level.
- Risks/study notes: Worth noting the absence of explicit `+zve64d` in this file; the test only asserts intrinsic emission, not vector floating-point computation.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vlte8.c`
- Purpose: Overloaded load-entry tests for 8-bit integer pointers.
- Important symbols/config: `int8_t*` and `uint8_t*` both lower to `llvm.riscv.sf.vlte8.i64`.
- Dependencies/integration: Minimal `+xsfmmbase` requirement.
- Risks/study notes: Small file, but it completes the element-width family used by `sf_vlte{8,16,32,64}`.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste16.c`
- Purpose: Tests overloaded 16-bit store-entry builtin lowering.
- Important symbols/config: `__riscv_sf_vste16(tss, base, vl)` is exercised with bf16/f16/i16/u16 pointers and always lowers to `llvm.riscv.sf.vste16.i64`.
- Dependencies/integration: Mirrors `sf_vlte16.c`, but for store-side tile/vector movement.
- Risks/study notes: Load/store symmetry means this is mostly guarding separate builtin declaration sets in the header.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste32.c`
- Purpose: Store-entry lowering tests for 32-bit pointee types.
- Important symbols/config: `float*`, `int32_t*`, `uint32_t*` all map to `llvm.riscv.sf.vste32.i64`.
- Dependencies/integration: Same `+xsfmmbase` path.
- Risks/study notes: Another pointer-overload test; IR type erasure means only Clang-side overload selection is under test.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste64.c`
- Purpose: Store-entry lowering tests for 64-bit element width.
- Important symbols/config: `double*`, `int64_t*`, `uint64_t*` all lower to `llvm.riscv.sf.vste64.i64`.
- Dependencies/integration: Same base extension dependency as the rest of the `vste` family.
- Risks/study notes: Paired with `sf_vlte64.c` to show consistent width-based API shape for tile memory operations.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vste8.c`
- Purpose: Store-entry lowering tests for 8-bit integer pointers.
- Important symbols/config: Signed/unsigned byte pointers both lower to `llvm.riscv.sf.vste8.i64`.
- Dependencies/integration: Minimal coverage file completing the `vste` width family.
- Risks/study notes: Simple, but useful for catching accidental omission of the smallest width overloads.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_vtmv_t_v.c`
- Purpose: Tests overloaded tile-move from RVV vector into tile state, the inverse direction of `sf_vtmv_v_t`.
- Important symbols/config: One wrapper per `m8` vector type across bf16/f16/f32/f64 and signed/unsigned integers; all call overloaded `__riscv_sf_vtmv_t_v`. Checks target `llvm.riscv.sf.vtmv.t.v.*`.
- Dependencies/integration: Same features as the non-overloaded counterpart: `+xsfmmbase`, `+zvfhmin`, `+zvfbfmin`, `+zve64d`.
- Risks/study notes: Since signed and unsigned integers again share raw LLVM element types, the frontend overload table is the main thing being exercised.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_16.c`
- Purpose: Tests policy-aware, non-overloaded 16-bit `sf_vfexp` builtins with explicit passthrough and mask policy variants.
- Important symbols/config: Covers `_tu`, `_tum`, `_tumu`, `_mu` suffix families for `f16mf4..m8`. Unmasked `_tu` passes `vd` as passthrough to plain intrinsic; masked forms use `llvm.riscv.sf.vfexp.mask.*` with policy immediates `2` (`tum`), `0` (`tumu`), `1` (`mu`).
- Dependencies/integration: Requires `+xsfvfexp16e`; these tests verify header-generated builtin naming and policy encoding, not just base intrinsic selection.
- Risks/study notes: This file is a direct map from mnemonic suffix to integer policy code, which is the key detail to study.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_32.c`
- Purpose: Same policy matrix for non-overloaded 32-bit `sf_vfexp`.
- Important symbols/config: Covers `f32mf2..m8` across `_tu/_tum/_tumu/_mu`; checks `llvm.riscv.sf.vfexp.*f32` and mask policy codes `2/0/1`.
- Dependencies/integration: Requires `+xsfvfexp32e` and `+zve32f`.
- Risks/study notes: Compare with the non-policy 32-bit file: the only structural IR difference is passthrough operand source and policy immediate.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexp_v_bf.c`
- Purpose: Policy-aware, non-overloaded bf16 `sf_vfexp` coverage.
- Important symbols/config: Same suffix matrix as the 16/32-bit float files but over `vbfloat16*` types; feature set adds `+zvfbfmin` and `+xsfvfbfexp16e`.
- Dependencies/integration: Ensures bf16-specific policy builtins exist and use the same policy encoding scheme as other `vfexp` families.
- Risks/study notes: Because bf16 support often has separate plumbing, this file is valuable for catching policy-variant omissions rather than wrong LLVM names.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexpa_v.c`
- Purpose: Policy-aware, non-overloaded `sf_vfexpa` coverage for half and float vectors.
- Important symbols/config: Covers `f16mf4..m8` and `f32mf2..m8` across `_tu/_tum/_tumu/_mu`; masked forms lower to `llvm.riscv.sf.vfexpa.mask.*` with policy codes `2/0/1`.
- Dependencies/integration: Needs `+xsfvfexpa`, `+zve64f`, `+zvfh`.
- Risks/study notes: This is the `vfexpa` analogue of the `vfexp` policy files; useful for comparing whether both intrinsic families use the same policy encoding contract.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/non-overloaded/sf_vfexpa_v_64.c`
- Purpose: Policy-aware non-overloaded `sf_vfexpa` coverage for f64 vectors.
- Important symbols/config: Covers `f64m1..m8` across `_tu/_tum/_tumu/_mu`; feature gate is `+xsfvfexpa64e`.
- Dependencies/integration: Confirms that the separate 64-bit extension still follows the common policy-immediate convention.
- Risks/study notes: Small, but important as a consistency check between 32/16-bit and 64-bit extensions.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_16.c`
- Purpose: Tests overloaded policy-aware 16-bit `sf_vfexp` API forms.
- Important symbols/config: Uses overloaded names `__riscv_sf_vfexp_tu`, `_tum`, `_tumu`, `_mu` instead of type-spelled builtin names; covers `f16mf2..m8` for `_tu` and `f16mf4..m8` for masked variants. LLVM checks match the same policy codes as non-overloaded tests.
- Dependencies/integration: Relies on `<sifive_vector.h>` overload resolution and explicit policy suffix helpers.
- Risks/study notes: This file mainly tests the public convenience API surface; it should stay behaviorally aligned with the non-overloaded policy file above.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_32.c`
- Purpose: Overloaded policy-aware 32-bit `sf_vfexp` coverage.
- Important symbols/config: Covers `f32mf2..m8` for `_tu/_tum/_tumu/_mu`; checks same `llvm.riscv.sf.vfexp.*f32` lowering and policy immediate mapping.
- Dependencies/integration: Same role as the 16-bit overloaded file but under `+xsfvfexp32e`.
- Risks/study notes: Helpful for studying how the overloaded policy API collapses many non-overloaded builtin spellings into a smaller suffix-based surface.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexp_v_bf.c`
- Purpose: Overloaded policy-aware bf16 `sf_vfexp` coverage.
- Important symbols/config: Covers `vbfloat16mf4..m8` across `_tu/_tum/_tumu/_mu`; LLVM lowering is the bf16 variant with policy codes `2/0/1`.
- Dependencies/integration: Depends on bf16 enablement plus overloaded policy helper declarations in the header.
- Risks/study notes: Good place to compare with both overloaded f16/f32 files and the non-overloaded bf16 file to understand API-layer differences versus IR sameness.

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/policy/overloaded/sf_vfexpa_v.c`
- Purpose: Overloaded policy-aware `sf_vfexpa` coverage for half and float vectors.
- Important symbols/config: Uses overloaded helpers `__riscv_sf_vfexpa_tu/_tum/_tumu/_mu`; covers `f16mf4..m8` and `f32mf2..m8`. Checks `llvm.riscv.sf.vfexpa.*` and masked policy encodings `2/0/1`.
- Dependencies/integration: Tests the public overloaded API for `vfexpa` against the same intrinsic contract used in non-overloaded policy files.
- Risks/study notes: This is the largest API-surface regression net in the set: multiple element sizes, mask types, and policy suffixes all converge here.
