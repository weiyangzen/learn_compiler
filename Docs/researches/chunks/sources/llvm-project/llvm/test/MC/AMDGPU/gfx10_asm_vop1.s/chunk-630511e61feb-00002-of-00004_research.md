## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vop1.s`

This chunk is a table-style LLVM MC test for AMDGPU GFX10 VOP1 assembly encodings. It exercises many unary vector instructions and verifies both canonical printed mnemonics and exact machine-code bytes through `// GFX10:` check comments.

Important visible instruction families include `v_ceil_f64`, `v_rndne_f64`, `v_floor_f64`, `v_fract_f32`, `v_trunc_f32`, `v_ceil_f32`, `v_rndne_f32`, `v_floor_f32`, `v_exp_f32`, `v_log_f32`, `v_rcp_f32`, `v_rcp_iflag_f32`, `v_rsq_f32`, `v_rcp_f64`, `v_rsq_f64`, `v_sqrt_f32`, `v_sqrt_f64`, `v_sin_f32`, `v_cos_f32`, `v_not_b32`, and `v_bfrev_b32`. The visible coverage spans `_e32`, `_e64`, `_sdwa`, and `_dpp` encodings where supported, plus the special `v_pipeflush` form.

The test heavily covers operand encoding boundaries and operand classes: low and high VGPRs such as `v5`, `v255`, `v[5:6]`, `v[254:255]`; SGPRs and SGPR pairs; special registers such as `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `m0`, and `ttmp`; inline constants like `0`, `-1`, `0.5`, `-4.0`; and literal constants such as `0xaf123456` and `0x3f717273`. For `_e64`, it also validates source modifiers and output modifiers including negation, absolute value, `clamp`, `mul:2`, `mul:4`, and `div:2`.

The `_sdwa` cases validate sub-dword controls: `dst_sel` values `BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`; `dst_unused` modes `UNUSED_PAD`, `UNUSED_SEXT`, and `UNUSED_PRESERVE`; `src0_sel` byte/word/dword selections; and source modifiers such as `-v1`, `|v1|`, and `sext(v1)` for integer-like operations. The `_dpp` cases validate lane permutation/control syntax including `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, and `bound_ctrl`.

Dependencies are implicit in the visible source: AMDGPU assembly syntax, GFX10 VOP1 encoding definitions, and LLVM’s MC/FileCheck-style test infrastructure using the `GFX10` check prefix. No includes, macros, or scripts are visible in this chunk.

Integration role: this file protects the assembler/disassembler contract for GFX10 VOP1 instructions by checking exact byte encodings and canonical disassembly text. It also tests default normalization, for example omitted SDWA fields being printed with defaults, omitted DPP masks defaulting in expected output, and some forms such as `v_pipeflush_e64` printing canonically as `v_pipeflush`.

Risks and study notes: the file is highly repetitive and byte-exact, so small encoding-table changes can cause broad failures. The most useful way to study it is by comparing repeated instruction blocks: opcode bytes change while operand encoding patterns stay consistent. Pay special attention to cases with defaulted modifiers and canonicalized output text, since those test parser/printer behavior in addition to raw encoding.
