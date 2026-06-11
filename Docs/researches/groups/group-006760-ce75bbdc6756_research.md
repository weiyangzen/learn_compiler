## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_dpp.s`
Negative MC test for `gfx1010/gfx1013` that proves many VOP/VOPC/VOPCX instructions reject the `_dpp` form under both `+wavefrontsize32` and `+wavefrontsize64`. Key surface area is DPP syntax (`dpp8`, `quad_perm`, `row_*`, `bank_mask`, `fi`) plus the shared `FileCheck` error `dpp variant of this instruction is not supported`; it integrates as a broad assembler-regression fence, but its long enumerative style is brittle if opcode support changes or error wording shifts.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e32.s`
This file checks that selected gfx10 instructions cannot be encoded in explicit `_e32` form, using `not llvm-mc` and exact `FileCheck` diagnostics. Important symbols are the rejected suffixes on arithmetic/bit ops like `v_add_co_u32_e32` and `v_mul_lo_u16_e32`; it guards opcode-format tables in the AMDGPU assembler, with the usual risk that table or message refactors require bulk testcase updates.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e64.s`
Single-case negative test asserting `v_swap_b32_e64` is not supported on gfx10. Its value is narrow but useful: it isolates one format restriction and keeps failure localization obvious if `e64` enablement or opcode classification changes.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_e64_dpp.s`
Large negative coverage matrix for gfx10 VOP3/VOP3P-style instructions with explicit `_e64_dpp` suffixes, spanning arithmetic, comparisons, conversions, transcendental ops, and pack/unpack forms. Important details are mixed operand kinds, DPP controls, literal/immediate use, clamp/abs/neg/op_sel-like syntactic pressure, and the canonical error `e64_dpp variant of this instruction is not supported`; this is an assembler capability boundary test, but its breadth makes it sensitive to any selective support expansion.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_sdwa.s`
Negative test for gfx10 SDWA rejection on a targeted set of ops (`_sdwa` forms with `dst_sel`, `dst_unused`, `src*_sel`). It integrates as format-gating coverage for the AMDGPU MC parser/encoder and is most useful for studying how SDWA syntax is parsed even when backend support is intentionally absent.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11-promotions-fake16.s`
Promotion/alias test for `gfx1100` with `-real-true16`, showing when omitted suffixes stay compact, when modifiers force `_e64`/`_e64_dpp`, and when explicit suffixes are accepted without changing encoding. Important symbols are the fake16 operand forms without `.l/.h`, DPP modifiers, VOPC destination choices (`s5`, `vcc_lo`, implicit `vcc_lo`), and matching encodings under `llvm-mc -show-encoding`; this file documents assembler promotion policy, with risk concentrated in fake16-vs-true16 divergence.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11-promotions.s`
Same promotion study as the previous file but under `+real-true16`, so half-precision operands use `.l/.h` and true16 register-lane syntax becomes part of the contract. It is a high-signal reference for how gfx11 promotion interacts with real true16 parsing, DPP, VOP3/VOP3P escalation, and implicit/explicit suffix normalization.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_features-fake16.s`
Feature-enable test for `gfx1150-1153` with `-real-true16`, focused on new allowance for VOP3 DPP `src1` to be an SGPR or inlinable constant. Key examples include `v_add3_u32_e64_dpp`, `v_cmp_*_e64_dpp`, `row_mirror`, `quad_perm`, and inline literals like `42` or `2.0`; it integrates as subtarget feature validation, and the main study point is how operand legality expands without involving true16 lane syntax.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_features.s`
Real-true16 companion to the previous file, preserving the same subtarget feature claim but expressing half operands with `.h/.l`. It is useful for comparing whether the new SGPR/inlinable-constant DPP allowance is orthogonal to true16 parsing, with encoding checks serving as the ABI-relevant contract.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_asm_salu_float.s`
Extensive positive encoding test for new gfx1150 SALU floating-point instructions: conversions, rounding ops, arithmetic, min/max, FMAC/FMA*K forms, packed conversions, and many `s_cmp_*_{f32,f16}` predicates. Important configuration is `llvm-mc -mcpu=gfx1150 -show-encoding`; important symbols are broad scalar operand coverage (`s*`, `vcc_*`, `ttmp*`, `m0`, `exec_*`, inline constants, literal immediates) and opcode-family consistency, making this file a primary study reference for scalar float ISA surface and operand encoding tables.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1150_unsupported.s`
Negative feature gate proving gfx1150 does not yet accept FP8/BF8 conversion and pack instructions, across plain, DPP, E64, and SDWA spellings. The repeated `instruction not supported on this GPU` diagnostic ties this file directly to subtarget enablement logic; it is the inverse of later gfx1170 positive coverage.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_features.s`
Small targeted feature test for gfx1170 VOPD encoding: dual `mov_b32` uses OpY `SRC2` source-cache when OpX is also `mov_b32`. It depends on `llvm-mc -show-encoding` and serves as a precise regression check for dual-issue operand-cache behavior rather than general parser coverage.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1-fake16.s`
Positive fake16 VOP1 coverage for new gfx1170 FP8/BF8 conversion instructions in `e32` form: `v_cvt_f32_{fp8,bf8}` and `v_cvt_pk_f32_{fp8,bf8}`. Study notes: source operands intentionally span SGPR, inline small integer, and VGPR; packed destination pairs like `v[2:3]` expose register-pair encoding rules.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1.s`
Real-true16/disassembly-checked companion to the previous file, adding `.l/.h` distinctions for packed source selection and round-trip verification via `%extract-encodings | llvm-mc -disassemble`. It is the authoritative visible test for how gfx1170 VOP1 FP8/BF8 ops should print and re-disassemble under true16-aware syntax.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp16-fake16.s`
Fake16 DPP16 coverage for gfx1170 VOP1 FP8/BF8 converters, specifically `quad_perm` plus explicit `row_mask`/`bank_mask` combinations. Its role is to show these new instructions participate in legacy DPP16 encoding space, with risk centered on pretty-printer normalization of default masks.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp16.s`
Real-true16 counterpart to the previous file; the comment notes the file still uses fake16-style spellings because broader true16 support is incomplete. That comment is itself a study note: parser/printing support is ahead of fully lane-qualified true16 test conversion.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp8-fake16.s`
Fake16 DPP8 coverage for gfx1170 FP8/BF8 VOP1 converters, testing both ascending and descending `dpp8` lane maps. It integrates as positive proof that the new opcodes work with DPP8 encodings and that the emitted encodings preserve the exact lane pattern.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1_dpp8.s`
Real-true16 companion to the previous file, again currently retaining non-lane-qualified spellings because of incomplete broader true16 migration. Use it as the positive reference for gfx1170 VOP1 DPP8 support, with the same lane-map and encoding expectations.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2-fake16.s`
Broad fake16 positive encoding test for gfx1170 `v_max_num_*` and `v_min_num_*` in VOP2/VOP3 space, covering f16/f32/f64 and many operand classes including SGPRs, special scalar sources, inline constants, and literals. Important study points are that f16/f32 stay `e32` when legal, f64 uses long encodings, and the test also round-trips through disassembly.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2.s`
Real-true16 version of the previous file, adding `.l/.h` operand-lane coverage for f16 and preserving the same operand-class matrix. This is a strong reference for how true16 half-lane selection is encoded in ordinary VOP2 forms before DPP or promotion comes into play.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_aliases-fake16.s`
Alias test proving legacy mnemonics `v_min_f*`/`v_max_f*` assemble to `v_min_num_*`/`v_max_num_*` on gfx1170 under fake16 mode. Its integration role is printer/parser compatibility rather than new opcode coverage, and the risk is mostly alias-policy churn.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_aliases.s`
Real-true16 companion to the alias test, showing the same aliasing while making f16 lane syntax explicit. This is a small but useful study file for understanding which printed mnemonic is canonical after assembly/disassembly.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_dpp16-fake16.s`
Extensive fake16 DPP16 matrix for gfx1170 `v_{max,min}_num_{f16,f32}`, exercising `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl/shr/ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`. It is effectively the format reference for DPP16 control encoding on these ops, with risk in the sheer number of print-normalization cases.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_dpp16.s`
Real-true16 version of the prior DPP16 matrix, adding `.l/.h` forms and demonstrating separate encodings for low/high half lanes. This is one of the clearest visible references for how true16 lane selection composes with DPP16 controls on gfx1170.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_dpp8-fake16.s`
Fake16 DPP8 coverage for `v_{max,min}_num_{f16,f32}`, focusing on `dpp8` lane maps and `fi` toggling with stable encodings. Its study value is in showing the compact DPP8 form and the effect of `fi` on the first opcode byte.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_dpp8.s`
Real-true16 companion to the previous file, additionally checking `.h` half-lane DPP8 encodings. It integrates as the positive lane-aware contract for gfx1170 true16 DPP8 support on these VOP2 ops.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_t16_err.s`
Negative true16 legality test ensuring certain `.l/.h` VOP2/DPP operands are invalid in `e32`/DPP forms when register 255 participates in prohibited positions. The important contract is the precise `invalid operand for instruction` locations; this file complements promotion tests by showing where the assembler must reject instead of silently rewriting.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_t16_promote.s`
Positive complement to the previous error file: the same hard true16 cases are accepted by promoting to `_e64` or `_e64_dpp`, with explicit `op_sel:[1,1,1]` for high-half cases and no `_e32` left in output. It is a direct study guide for gfx1170 true16 promotion rules, especially around `v255`, DPP, and when operand pressure forces VOP3-style encodings.
