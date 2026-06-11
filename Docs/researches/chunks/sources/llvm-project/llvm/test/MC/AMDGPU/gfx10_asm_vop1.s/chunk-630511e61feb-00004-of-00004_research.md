## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vop1.s`

This chunk is a generated-style LLVM MC assembly test for AMDGPU GFX10 VOP1 instruction encodings. It validates that selected unary vector instructions assemble to exact byte encodings and, through `// GFX10:` check lines, likely disassemble/print back in the expected canonical syntax.

Visible instruction families covered include `v_frexp_exp_i16_f16`, `v_floor_f16`, `v_ceil_f16`, `v_trunc_f16`, `v_rndne_f16`, `v_fract_f16`, `v_sin_f16`, `v_cos_f16`, `v_cvt_norm_i16_f16`, `v_cvt_norm_u16_f16`, plus `v_swap_b32` and `v_swaprel_b32`. Most are tested across `_e32`, `_e64`, `_sdwa`, and `_dpp` forms where applicable.

Important configuration/syntax under test:
- Operand source classes: VGPRs such as `v1`, `v255`; SGPRs such as `s1`, `s101`; special registers `vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, `exec_hi`; inline literals like `0`, `-1`, `0.5`, `-4.0`; and literal constants such as `0xfe0b`, `0x3456`.
- E64 modifiers: source negation `-v1`, absolute value `|v1|`, and `clamp`.
- SDWA modifiers: `dst_sel` values `BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`; `dst_unused` values `UNUSED_PAD`, `UNUSED_SEXT`, `UNUSED_PRESERVE`; `src0_sel` values `BYTE_*`, `WORD_*`, `DWORD`; scalar-source SDWA encodings.
- DPP controls: `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, and `bound_ctrl`.

Dependencies are external to the chunk but visible conventions tie this to LLVM’s AMDGPU MC assembler/disassembler test machinery: assembly source lines are paired with `GFX10` check-prefix comments and exact `encoding: [...]` byte sequences. The file’s integration role is regression coverage for GFX10 VOP1 opcode selection, operand encoding, modifier bit placement, and canonical printed forms.

Risks and maintenance notes:
- The file is highly repetitive, so small copy/paste mistakes in instruction names, expected bytes, or modifiers are hard to spot manually.
- Boundary registers `v255` and `s101` are intentionally covered; changes to register encoding tables can break many lines at once.
- Literal operands expand E32 encodings to include trailing literal bytes, while inline constants do not; this distinction is important when editing expected encodings.
- Several DPP cases input `bound_ctrl:0` but expect printed `bound_ctrl:1` with byte `0x08`; preserve this visible canonicalization unless the assembler semantics change intentionally.
- The chunk begins mid-test, so earlier file-level `RUN:` lines and the beginning of the preceding instruction block are not visible here.
