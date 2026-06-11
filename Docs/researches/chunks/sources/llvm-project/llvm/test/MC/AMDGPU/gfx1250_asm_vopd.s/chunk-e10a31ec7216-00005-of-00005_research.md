## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vopd.s`

This chunk is part of an LLVM MC AMDGPU assembler test for `gfx1250` VOPD dual-issue instructions. It is a generated-looking matrix of assembly cases verifying both successful encoding under `GFX12` and rejection under a wave64 mode via `W64-ERR`.

Important symbols and patterns:

- Primary instruction form: `v_dual_* ... :: v_dual_* ...`
- RHS instructions covered here include `v_dual_lshrrev_b32` and `v_dual_ashrrev_i32`.
- LHS instructions covered include `v_dual_min_num_f32`, `v_dual_mov_b32`, `v_dual_mul_dx9_zero_f32`, `v_dual_mul_f32`, `v_dual_sub_f32`, `v_dual_subrev_f32`, `v_dual_add_f32`, `v_dual_cndmask_b32`, `v_dual_fmaak_f32`, `v_dual_fmac_f32`, `v_dual_fmamk_f32`, and `v_dual_max_num_f32`.
- Operands exercise VGPRs (`v1`, `v2`, `v3`, `v4`, `v5`, `v6`, `v255`), SGPR/special registers (`s1`, `s105`, `ttmp15`, `vcc_lo`, `vcc_hi`, `exec_lo`, `exec_hi`, `m0`, `null`, `src_scc`), inline constants (`-1`, `0.5`), and literal constants (`0xaf123456`).
- Expected encodings are asserted with `// GFX12:` comments, including 8-byte VOPD encodings and 12-byte forms when a literal immediate is present.
- Each instruction has a paired `// W64-ERR:` expectation: `error: instruction requires wavesize=32`.

Dependencies and integration role:

- This is lit/FileCheck-style test data for LLVM’s MC layer, specifically AMDGPU assembly parsing and encoding.
- It depends on AMDGPU register naming, operand encoding rules, literal handling, and wave-size feature validation in the assembler.
- The repeated `:[[@LINE-2]]:1:` diagnostics bind each expected wave64 error to the corresponding assembly line, so line spacing is semantically important.

Risks:

- The file is fragile to bulk edits: inserting/removing lines around checks can invalidate `@LINE-2` diagnostics.
- Encoding bytes are ABI/binary-tooling-sensitive; changing instruction definitions, register encodings, operand order, literal encoding, or VOPD packing will require coordinated updates.
- The repetitive matrix makes copy/paste errors hard to spot, especially where similar opcodes differ by only one byte, such as `lshrrev` versus `ashrrev` or `sub` versus `subrev`.
- Literal immediate cases must preserve the trailing little-endian bytes `0x56,0x34,0x12,0xaf`.

Study notes:

- Treat this chunk as an oracle for assembler behavior, not executable shader logic.
- The central invariant visible here is: these VOPD forms assemble for `GFX12` wave32 and must be rejected for wave64.
- Good review strategy is to compare opcode-byte deltas across instruction families while checking that operand substitutions only affect the expected source/destination byte fields.
