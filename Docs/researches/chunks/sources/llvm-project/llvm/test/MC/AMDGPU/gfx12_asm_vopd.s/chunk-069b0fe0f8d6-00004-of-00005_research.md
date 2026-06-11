## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopd.s`

This chunk is a generated-style LLVM MC assembler test for AMDGPU GFX12 VOPD dual-issue vector instructions. It enumerates many legal paired forms using `::`, then checks exact emitted encodings with `// GFX12:` and checks rejection under wave64 with `// W64-ERR:`.

Important instruction families visible here include `v_dual_mul_dx9_zero_f32`, `v_dual_mul_f32`, `v_dual_sub_f32`, and `v_dual_subrev_f32` paired with operations such as `v_dual_add_f32`, `v_dual_add_nc_u32`, `v_dual_and_b32`, `v_dual_cndmask_b32`, `v_dual_dot2acc_f32_f16`, `v_dual_fmaak_f32`, `v_dual_fmac_f32`, `v_dual_fmamk_f32`, `v_dual_lshlrev_b32`, `v_dual_max_num_f32`, `v_dual_min_num_f32`, `v_dual_mov_b32`, and other dual multiply/sub variants.

The test stresses operand encoding rather than program behavior. It covers VGPR operands such as `v1`, `v2`, `v3`, `v4`, `v5`, `v6`, `v255`; scalar/special operands such as `s1`, `s105`, `m0`, `null`, `src_scc`, `vcc_lo`, `vcc_hi`, `exec_lo`, `exec_hi`, `ttmp15`; inline constants like `-1` and `0.5`; and literal constants such as `0xaf123456` and `0xfe0b`. Literal-using forms have longer encodings, usually appending little-endian immediate bytes like `[0x56,0x34,0x12,0xaf]`.

The main dependency is LLVM’s MC/FileCheck test infrastructure plus AMDGPU assembler/disassembler support for GFX12. The visible check prefixes imply at least two assembler runs: one accepting GFX12 wave32 encodings and one expecting diagnostics for wave64. Every visible instruction has `// W64-ERR: :[[@LINE-2]]:1: error: instruction requires wavesize=32`, making wavesize gating a central part of the test contract.

Integration-wise, this file protects AMDGPU VOPD instruction definitions, operand class selection, literal handling, special register encoding, and wave32-only validation. Because exact byte encodings are asserted, changes in TableGen instruction definitions, operand encoders, alias parsing, or diagnostics will break this test quickly.

Risks and study notes: the file is highly repetitive and likely generated, so hand edits are error-prone. The important signal is the matrix coverage: first-slot opcode changes alter bytes around the `0xc8/0xc9` words, second-slot opcode changes alter paired operation bits, and operand choices validate register/immediate encoding edge cases. When debugging failures, compare whether the mismatch is in source operand bytes, destination bytes, literal suffix bytes, or the wave64 diagnostic.
