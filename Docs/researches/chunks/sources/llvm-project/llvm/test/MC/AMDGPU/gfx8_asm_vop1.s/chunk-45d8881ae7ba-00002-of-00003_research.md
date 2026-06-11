## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vop1.s` (chunk 2/3)

This chunk is a dense MC encoding test corpus for GFX8 AMDGPU `VOP1`-class instructions. Its purpose is not algorithmic behavior but assembler coverage: each assembly spelling is paired with a `// CHECK:` line that locks the expected canonical mnemonic form and exact byte encoding. The visible region stresses a broad set of unary ops and conversion ops, including `v_cvt_off_f32_i4`, `v_cvt_rpi_i32_f32`, `v_cvt_u16_f16`, `v_cvt_u32_f32`, `v_cvt_u32_f64`, `v_exp_*`, `v_ffbh_*`, `v_ffbl_b32`, `v_floor_*`, `v_fract_*`, `v_frexp_exp_*`, `v_frexp_mant_*`, and `v_log_f16`.

Important symbols/configuration visible here are operand/modifier families rather than named functions. The test systematically exercises:
- Source kinds: literals (`-1`, `0.5`, hex immediates), SGPR/VGPR operands, special registers (`exec_hi`, `flat_scratch_lo`, `vcc_hi`, `m0`, `ttmp11`, `src_execz`, `src_lds_direct`, `src_scc`, `src_vccz`), and 64-bit register pairs like `v[1:2]`, `s[2:3]`, `vcc`, `exec`, `tba`, `tma`.
- Encoding forms: base `_e32`, DPP (`*_dpp`), and SDWA (`*_sdwa`).
- Operand modifiers: negation, absolute value, `sext(...)`, `clamp`, `bound_ctrl`, `row_mask`, `bank_mask`, `quad_perm`, `row_*`, `wave_*`, and SDWA selectors such as `dst_sel`, `dst_unused`, `src0_sel`.
- Canonicalization/defaulting behavior: several inputs omit fields and the `CHECK` line confirms the assembler fills defaults, e.g. implicit `src0_sel:DWORD`, default `dst_unused`, or normalized `bound_ctrl:1` despite source text using `bound_ctrl:0`.

Dependencies and integration role are test-harness level. The chunk depends on LLVM’s AMDGPU MC parser/encoder and on `FileCheck`-style textual verification via the `// CHECK:` comments. It acts as a backend regression net for instruction syntax normalization and binary emission, especially for alternative source classes and packed/DPP encodings. No `RUN:` lines are visible in this chunk, so the exact driver command is defined elsewhere in the file.

Main risks this chunk guards against are backend regressions in operand decoding tables, modifier bit placement, alias/canonical spelling rules, and special-register numbering. It is especially valuable because the patterns are highly repetitive but encode different opcode bytes and modifier bits; a small tablegen/backend change could silently break only one variant such as SDWA selector defaults, DPP masks, literal folding, or 64-bit pair handling.

Study notes:
- Read this as a matrix, not line-by-line logic: opcode family × source kind × encoding form × modifier combination.
- The `CHECK` line is the real assertion surface; differences between source text and `CHECK` text reveal canonicalization rules.
- DPP cases encode lane-routing and mask behavior in the trailing bytes; SDWA cases encode sub-dword selectors and unused-destination policy.
- 64-bit forms (`f64`, paired registers, `exec`/`vcc` without `_hi/_lo`) are a separate operand-class path worth comparing against the 32-bit unary cases.
