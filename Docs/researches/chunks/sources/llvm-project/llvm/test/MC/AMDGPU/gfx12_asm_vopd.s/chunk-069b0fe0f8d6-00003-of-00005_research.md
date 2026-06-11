## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopd.s`

This chunk is part of an LLVM MC assembler test for AMDGPU GFX12 VOPD dual-issue instructions. It consists almost entirely of generated-style assembly cases plus `FileCheck` expectations validating exact encodings and wave-size diagnostics.

Purpose:
- Verifies that many `v_dual_*` instruction pairings assemble for `GFX12`.
- Checks exact byte encodings for VOPD packets using comments like `// GFX12: ... ; encoding: [...]`.
- Checks that the same instructions are rejected under wave64 mode via `// W64-ERR: ... error: instruction requires wavesize=32`.

Important instruction families visible:
- Primary/paired ops include `v_dual_max_num_f32`, `v_dual_min_num_f32`, `v_dual_mov_b32`, and `v_dual_mul_dx9_zero_f32`.
- Partner ops include `v_dual_add_f32`, `v_dual_add_nc_u32`, `v_dual_and_b32`, `v_dual_cndmask_b32`, `v_dual_dot2acc_f32_f16`, `v_dual_fmaak_f32`, `v_dual_fmac_f32`, `v_dual_fmamk_f32`, `v_dual_lshlrev_b32`, `v_dual_mul_f32`, `v_dual_sub_f32`, and `v_dual_subrev_f32`.

Operands and encoding coverage:
- Exercises vector registers including boundary-like `v255`.
- Exercises scalar/special sources: `s1`, `s105`, `m0`, `exec_lo`, `exec_hi`, `vcc_lo`, `vcc_hi`, `ttmp15`, `src_scc`, and `null`.
- Exercises inline/immediate operands such as `-1`, `0.5`, `0xaf123456`, and `0xfe0b`.
- Immediate forms expand encodings from 8 bytes to 12 bytes when literal constants are emitted.
- The `::` separator is central: each test line encodes a VOPD pair, not two independent ordinary instructions.

Dependencies and integration role:
- This is consumed by LLVM’s lit/FileCheck-based MC test infrastructure.
- It depends on AMDGPU assembler/disassembler support for GFX12 VOPD syntax, operand parsing, register encodings, literal handling, and wave-size feature validation.
- It acts as regression coverage for binary encoding stability: even small TableGen or encoder changes will be caught by byte-for-byte `encoding:` checks.

Risks:
- The file is highly repetitive and likely generated or mechanically produced; manual edits are error-prone.
- `W64-ERR` line references use `:[[@LINE-2]]`, so inserting/removing lines between an instruction and its expected diagnostic can silently break test intent.
- Encoding expectations are brittle by design; changing operand legality, register numbering, literal placement, or opcode fields requires synchronized updates.
- Because this is only a chunk, top-level `RUN:` lines, check prefixes, target flags, and generation context are not visible here.

Study notes:
- The opcode byte patterns show families grouped by the first instruction: for example `v_dual_max_num_f32` encodings use `0xca`, `v_dual_min_num_f32` also uses `0xca` with different opcode fields, and `v_dual_mul_dx9_zero_f32` cases show `0xc9` in the fourth byte.
- The test matrix intentionally varies both sides of the dual instruction to cover operand class interactions.
- Treat this file as ABI/binary-tooling relevant: its main value is preserving assembler-to-machine-code behavior for GFX12 VOPD instructions.
