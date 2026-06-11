## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s`

This chunk is an LLVM MC assembler encoding test for AMDGPU GFX12 VOP3 DPP16 “fake16” forms. It verifies that specific `v_maximumminimum_f16` and `v_minimummaximum_f16` instruction variants assemble to exact byte encodings under `// GFX12:` FileCheck-style expectations.

Important visible symbols are the two mnemonics:

- `v_maximumminimum_f16`
- `v_minimummaximum_f16`

The cases exercise operand encoding breadth: VGPRs such as `v1`, `v2`, `v255`; SGPRs such as `s2`, `s105`; special registers such as `vcc_hi`, `vcc_lo`, `exec_hi`, `exec_lo`, `src_scc`, `null`, and `ttmp15`; inline literals/immediates such as `2.0`, `-1`, and `0.5`; and source modifiers including negation, absolute value, combined `-|...|`, and `clamp`.

The DPP16 controls under test include `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, and `row_xmask`, along with `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`. The expected byte arrays show that the two mnemonics share most encoding structure but differ in the opcode byte: visible examples use `0x6f` for `v_maximumminimum_f16` and `0x6e` for `v_minimummaximum_f16`.

Dependencies are implicit in LLVM’s AMDGPU MC test infrastructure: the assembler must parse AMDGPU syntax, apply GFX12-specific instruction definitions, encode VOP3/DPP16 fields, and compare output against the `GFX12` check lines. No driver command or RUN line is visible in this chunk.

Integration role: this file guards ABI/binary-tooling behavior for AMDGPU assembly by pinning exact machine-code encodings. It is especially relevant for assembler/disassembler changes, TableGen instruction definitions, operand modifier handling, and DPP control-field encoding.

Risks and edge cases visible here include dense bitfield coverage where small parser or TableGen changes can silently alter encodings; special-register aliases with high encoded values; interaction between source modifiers and DPP controls; and boundary values such as `v255`, `row_shl:15`, `row_xmask:15`, masks `0x0`/`0xf`, and `fi`/`bound_ctrl` combinations. The chunk begins mid-line (`imumminimum_f16...`), so the first visible instruction may be truncated and should not be studied as a complete source line without the previous chunk.

Study notes: compare paired `v_maximumminimum_f16` and `v_minimummaximum_f16` cases side by side; nearly identical operands make opcode-field differences easy to isolate. The later tests are the most useful for understanding how modifiers, special operands, masks, and DPP controls combine into the final 12-byte encoding.
