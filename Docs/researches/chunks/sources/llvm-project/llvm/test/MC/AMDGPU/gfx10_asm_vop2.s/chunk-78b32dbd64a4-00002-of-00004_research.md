## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vop2.s`

Purpose: this chunk is an LLVM MC assembler regression test for AMDGPU GFX10 VOP2 instruction encodings. It consists of assembly instructions followed by `// GFX10:` FileCheck expectations that verify the printed instruction form and exact emitted bytes.

Important symbols/configuration: the visible test cases cover VOP2 instructions and variants including `v_max_f32`, `v_min_i32`, `v_max_i32`, `v_min_u32`, `v_max_u32`, shifts (`v_lshrrev_b32`, `v_ashrrev_i32`, `v_lshlrev_b32`), bitwise ops (`v_and_b32`, `v_or_b32`, `v_xor_b32`, `v_xnor_b32`), multiply-add forms (`v_mac_f32`, `v_madmk_f32`, `v_madak_f32`), and no-carry add/sub (`v_add_nc_u32`, `v_sub_nc_u32`). Each instruction is exercised across `_e32`, `_e64`, `_sdwa`, and `_dpp` encodings where applicable.

Dependencies: the file depends on LLVM’s MC test harness convention, the AMDGPU assembler/disassembler printer, and FileCheck prefixes such as `GFX10`. The actual `RUN:` lines are not visible in this chunk, but the check comments imply use of an assembler mode targeting GFX10.

Integration role: this is ABI/binary-tooling-relevant coverage because it locks down byte-level instruction encodings for GFX10. It verifies operand encoding for VGPRs like `v1`, `v2`, `v5`, `v255`; SGPR/special operands like `s1`, `s101`, `s103`, `vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, `exec_hi`, and `ttmp11`; inline constants such as `0`, `-1`, `0.5`, `-4.0`; and literal constants such as `0xaf123456`, `0x3f717273`, `0x11213141`, and `0xa1b1c1d1`.

Risks: this chunk is highly repetitive but sensitive to small encoding changes. A typo in an expected byte can mask or falsely report assembler regressions. The visible `bound_ctrl:0` inputs checking as `bound_ctrl:1` may be intentional target syntax normalization, but it is a noteworthy semantic mismatch to verify against surrounding tests or AMDGPU DPP rules. The chunk begins and ends mid-test, so local context such as test invocation, preceding instruction group, and the remainder of `v_sub_nc_u32_sdwa` is unavailable.

Study notes: SDWA coverage checks `dst_sel`, `dst_unused`, `src0_sel`, `src1_sel`, `sext(...)`, and `clamp` encoding/defaulting behavior. DPP coverage checks `quad_perm`, row operations (`row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`), `row_mask`, `bank_mask`, and modifier bits for negation/absolute value where supported. E64 coverage exercises source operand classes and modifiers such as `clamp`, `mul:2`, `mul:4`, and `div:2` on `v_mac_f32`.
