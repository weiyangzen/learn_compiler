## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3c_dpp16.s`

This chunk is an LLVM MC assembler test for AMDGPU `gfx12` VOP3 compare instructions using the `_e64_dpp` DPP16 form. It validates both accepted encodings and rejected operand forms across wave32 and wave64 modes.

Important visible patterns:

- Instructions covered include many `v_cmp_*_e64_dpp` variants: floating comparisons such as `lg`, `lt`, `neq`, `nge`, `ngt`, `nle`, `nlg`, `nlt`, `o`, `u`; integer comparisons such as `lt`, `ne` for signed/unsigned `i16/i32/u16/u32`.
- DPP controls tested include `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, and `row_xmask`.
- Operand modifiers are tested for floating forms: `-`, `| |`, `-| |`, `clamp`, and `op_sel` implied by `.l` / `.h` half selectors.
- DPP option fields include `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`. The expected disassembly sometimes omits `bound_ctrl:0` or `fi:0`, showing canonical printer behavior.
- Destination operand legality is wave-size dependent:
  - Wave32 accepts single SGPR-like destinations such as `s5`, `s105`, `vcc_lo`, `vcc_hi`, `ttmp15`.
  - Wave64 accepts pair destinations such as `s[10:11]`, `s[104:105]`, `vcc`, `ttmp[14:15]`.
  - The opposite form is checked with `W32-ERR` or `W64-ERR`.
- `null` destination cases are accepted under generic `GFX12` checks, independent of the wave-specific error split shown for SGPR/VCC/TTMP destinations.

Dependencies and integration role:

- This is a lit/FileCheck-style MC test consumed by LLVM’s AMDGPU assembler/disassembler test suite.
- Check prefixes visible here are `W32`, `W64`, `W32-ERR`, `W64-ERR`, and `GFX12`.
- The test depends on exact AMDGPU MC parser validation, operand printer canonicalization, and byte-level instruction encoding stability.
- It is ABI/binary-tooling relevant because each accepted instruction has an exact `encoding: [...]` byte sequence, so changes in operand encoding, DPP control packing, destination register encoding, or modifier bits will break the test.

Risks and maintenance notes:

- The file is highly generated/repetitive; manual edits risk inconsistent coverage between wave32 and wave64 blocks.
- Error line checks use `:[[@LINE-n]]:` offsets, so inserting or deleting lines near a checked instruction can silently desynchronize diagnostics.
- Column numbers differ by mnemonic length, for example errors at columns `21`, `22`, or `23`; renaming or reformatting mnemonics/operands affects expected diagnostics.
- Canonical disassembly is part of the contract: examples with `fi:0` in input often print without it, while `fi:1` is retained.
- Half-register syntax `.l` / `.h` is validated through expected `op_sel:[...]`; changes to implicit `op_sel` printing or encoding will affect many cases.

Study notes:

- Read each instruction triplet as: assembly input, expected successful disassembly/encoding for the valid wave mode, and expected invalid-operand diagnostic for the invalid wave mode.
- The repeated encoding fields make useful landmarks: DPP control bytes vary with `quad_perm`/row operations, while opcode bytes distinguish comparison predicates and data types.
- `null` destination tests exercise maximal operands like `v255`, modifier combinations, clamp, `row_xmask:15`, masks, and `fi:1`, making them dense edge cases for parser and encoder behavior.
