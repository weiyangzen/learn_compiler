## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3-fake16.s`

This chunk is an AMDGPU MC assembler encoding regression test for GFX12 VOP3-style instructions, including many “fake16”/packed or half-width forms. Each assembly instruction is paired with `// GFX12:`, `// W32:`, `// W64:`, or error-prefix checks that assert the printed form and exact machine-code byte encoding.

Important covered instruction families include `v_permlane16*`, `v_qsad_pk_u16_u8`, `v_readlane_b32`, `v_writelane_b32`, `v_sad_*`, `v_sub*_co_u32`, `v_sub_nc_*`, `v_trig_preop_f64`, `v_xad_u32`, `v_xor3_b32`, `v_xor_b16`, `v_minimum*`, `v_maximum*`, `v_minimummaximum*`, `v_maximumminimum*`, and scalar-result transcendental-like forms such as `v_s_exp_*`, `v_s_log_*`, `v_s_rcp_*`, `v_s_rsq_*`, and `v_s_sqrt_*`.

The test stresses operand encoding across VGPRs, SGPRs, register pairs, special registers, literals, and inline constants: `v0`/`v255`, `s1`/`s105`, `s[12:13]`, `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `ttmp*`, `m0`, `null`, `src_scc`, `-1`, `0.5`, `2`, `0xfe0b`, `0xaf12`, and `0xaf123456`. It also validates modifiers such as `clamp`, `op_sel:[...]`, absolute/negate combinations like `-|src_scc|`, and output modifiers `mul:2`, `mul:4`, and `div:2`.

The visible dependency surface is LLVM’s MC test/FileCheck style: prefix comments encode expected assembler output, expected binary encodings, and expected diagnostics. The actual `RUN:` lines and target invocation are outside this chunk, so the precise lit commands are not visible.

Its integration role is binary-tooling regression coverage for the AMDGPU assembler/parser/encoder on GFX12. The W32/W64 sections are especially important for `v_sub_co_u32` and `v_subrev_co_u32`, where carry-out operands differ by wave mode: scalar single-register destinations are accepted in W32 and rejected in W64, while SGPR-pair or `vcc` destinations are accepted in W64 and rejected in W32.

Risks and maintenance notes: the file is encoding-brittle by design; small changes in operand-table definitions, special-register numbering, modifier bit placement, or wave-mode validation will cause many check failures. The chunk starts mid-check, so context such as test generation method, file header, and full prefix matrix is unavailable. Study it as a dense matrix of operand-class and modifier coverage rather than handwritten examples of normal AMDGPU assembly.
