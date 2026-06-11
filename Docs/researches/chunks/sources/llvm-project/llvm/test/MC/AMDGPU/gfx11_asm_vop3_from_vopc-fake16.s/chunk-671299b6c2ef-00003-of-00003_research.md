## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_from_vopc-fake16.s`

This chunk is part of an LLVM MC assembler test for AMDGPU GFX11 VOP3 comparison instructions, specifically “fake16” VOPC-derived aliases in `_e64` form. It verifies that assembler parsing accepts or rejects destination register forms differently under wave32 and wave64 modes, and that accepted forms encode to exact byte sequences.

Important symbols and patterns visible here:

- Instructions covered include `v_cmp_tru_f16_e64`, `v_cmp_tru_f32_e64`, `v_cmp_tru_f64_e64`, `v_cmp_u_f16_e64`, `v_cmp_u_f32_e64`, and `v_cmp_u_f64_e64`.
- The expected disassembly often normalizes `v_cmp_tru_*` to `v_cmp_t_*`, indicating an assembler alias or mnemonic canonicalization path.
- Check prefixes:
  - `GFX11` validates generally accepted encodings.
  - `W32` validates wave32-only scalar single-register destinations such as `s5`, `s105`, `ttmp15`, `vcc_hi`, `vcc_lo`.
  - `W64` validates wave64 pair destinations such as `s[10:11]`, `s[104:105]`, `ttmp[14:15]`, and `vcc`.
  - `W32-ERR` / `W64-ERR` assert precise rejection diagnostics for invalid destination width in the opposite wave mode.
- Operand coverage is broad: scalar registers, vector registers, register pairs, `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `m0`, `null`, `src_scc`, `ttmp`, inline constants, literal immediates, abs/neg modifiers, and `clamp`.

Dependencies and integration role:

- This is lit/FileCheck-style test input for LLVM’s AMDGPU MC layer.
- It depends on the AMDGPU assembler recognizing GFX11 VOP3 encodings and applying wave-size-sensitive operand validation.
- The byte arrays after `encoding:` are ABI/binary-tooling-relevant: they lock down exact machine-code emission for accepted operand combinations.
- Error checks use `:[[@LINE-N]]:<column>: error: invalid operand for instruction`, so line offsets and operand column positions are part of the test contract.

Risks:

- The file is highly generated or table-like; manual edits can easily desynchronize instruction lines, `@LINE` references, expected diagnostic columns, or encodings.
- Changing register parsing, VOP3 operand classes, fake16/VOPC aliasing, or wave32/wave64 destination legality could cause many failures in this file.
- The same operand matrix is repeated across f16/f32/f64 and `tru`/`u` variants, so a systematic backend change may require coordinated updates rather than isolated fixes.
- Literal encodings differ by type and operand position; replacing constants without recalculating bytes would make the test misleading.

Study notes:

- The central behavior under test is destination width legality: wave32 accepts single SGPR-like destinations where wave64 expects SGPR pairs or `vcc`.
- Source operands are intentionally varied to exercise modifier bits, literal emission, special-register encoding, and VGPR/SGPR pair handling.
- The `null ... clamp` cases are useful anchors for understanding full VOP3 modifier encoding because they combine literal operands, abs/neg modifiers, and clamp.
- Treat this chunk as a conformance matrix for AMDGPU MC encoding rather than executable shader logic.
