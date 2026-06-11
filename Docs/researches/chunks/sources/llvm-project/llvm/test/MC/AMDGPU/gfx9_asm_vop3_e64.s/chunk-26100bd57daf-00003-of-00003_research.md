## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop3_e64.s`

This chunk is a dense LLVM MC regression test for AMDGPU `gfx9` VOP3 E64 assembly encoding. It consists of assembly instructions followed by `// CHECK:` expectations that verify canonical printed operands and exact 8-byte machine encodings.

Important covered instruction families include `v_mbcnt_hi/lo_u32_b32`, `v_med3_*`, `v_min3_*`, `v_min_f64`, `v_mul_f64`, `v_mul_hi_*`, `v_mul_lo_u32`, `v_or3_b32`, `v_pack_b32_f16`, `v_perm_b32`, `v_qsad_*`, `v_mqsad_*`, `v_msad_u8`, `v_sad_*`, `v_sub_i16/i32`, `v_trig_preop_f64`, `v_readlane_b32`, `v_writelane_b32`, and `v_xad_u32`. The test matrix stresses VGPR/SGPR operands, register-pair operands such as `v[1:2]`, special registers and aliases like `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `flat_scratch`, `m0`, `ttmp15`, literals such as `-1`, `0`, `0.5`, `-4.0`, and modifiers including `clamp`, `mul:2`, `mul:4`, `div:2`, source negation, absolute value, and `op_sel`.

Dependencies are visible through the `CHECK` syntax: this file is intended for LLVM’s MC test flow with FileCheck-style matching. It depends on AMDGPU assembler/disassembler operand parsing, register alias resolution, literal encoding, VOP3 E64 modifier-bit encoding, and instruction opcode tables for `gfx9`. The exact byte arrays make this especially relevant to binary tooling: any change in operand encoding, opcode assignment, or modifier bit placement will produce a direct regression.

Its integration role is to lock down the assembler’s accepted syntax and emitted encodings for a broad slice of VOP3 E64 instructions. It also verifies canonical disassembly/printing choices, for example default `op_sel:[0,...]` being omitted while non-default selections are retained.

Main risks are test brittleness and coverage skew. The file is large and repetitive, so a systematic encoding bug may affect many checks, while a missing operand class or modifier combination might still be absent. Register aliases are a particular risk area because the same semantic register can appear as whole-register aliases (`exec`, `vcc`, `flat_scratch`) or hi/lo components depending on operand width.

Study notes: read the byte arrays by comparing nearby variants. The opcode bytes change by instruction family, while destination, source selectors, abs/neg, clamp, op_sel, and omod bits can be learned by diffing otherwise identical lines. The chunk starts mid-file, so run lines, target directives, and earlier instruction coverage are not visible here.
