## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3.s`

Partial view of an LLVM AMDGPU MC assembly test for GFX11 VOP3 instruction parsing and encoding. The chunk is mostly declarative test cases: each instruction line is paired with expected disassembly text and byte encoding in `// GFX11:`, `// W32:`, `// W64:`, `// W32-ERR:`, and `// W64-ERR:` comments.

Important covered instruction families include SAD/MSAD/MQSAD/QSAD operations, integer and FP multiply variants, bitwise 3-input ops, 16-bit packed/half-select ops, lane read/write ops, permute lane ops, subtract-with-carry-out variants, and trig preop:
`v_mqsad_u32_u8`, `v_msad_u8`, `v_mul_f64`, `v_mul_hi_i32`, `v_mul_hi_u32`, `v_mul_lo_u16`, `v_mul_lo_u32`, `v_mullit_f32`, `v_or3_b32`, `v_or_b16`, `v_pack_b32_f16`, `v_perm_b32`, `v_permlane16_b32`, `v_permlanex16_b32`, `v_qsad_pk_u16_u8`, `v_readlane_b32`, `v_sad_*`, `v_sub*_co_u32`, `v_sub_nc_*`, `v_trig_preop_f64`, `v_writelane_b32`, `v_xad_u32`, `v_xor3_b32`, and `v_xor_b16`.

The visible configuration is expressed through check prefixes and operand forms. `GFX11` validates normal GFX11 encodings; `W32` and `W64` distinguish wave32 vs wave64 behavior for carry-out operands in `v_sub_co_u32` and `v_subrev_co_u32`. The test intentionally exercises VGPRs, SGPRs, SGPR pairs, `vcc`, `exec`, `m0`, `ttmp`, `null`, `src_scc`, inline constants, 32-bit literals, `clamp`, `op_sel`, absolute/negate modifiers, and output modifiers such as `mul:2`, `mul:4`, and `div:2`.

Dependencies are the AMDGPU assembler/parser, operand validation, VOP3 encoding tables, and the test checker consuming these prefixes. The file’s integration role is as an encoding oracle: it locks down exact byte output and accepted/rejected operand combinations for GFX11 VOP3 instructions.

Risks are mainly maintenance risks. The repeated patterns make copy/paste encoding mistakes easy, especially around literal operands, `op_sel` bits, clamp/output modifiers, and wave-size-specific carry-out register rules. Study this chunk as a matrix of operand classes against instruction forms rather than as executable logic; the important behavior is which spellings assemble, which fail under `W32`/`W64`, and the exact bytes produced.
