## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3-fake16.s`

This chunk is part of an LLVM MC assembler/disassembler-style test for AMDGPU GFX11 VOP3 “fake16” instruction forms. It consists of assembly instructions followed by `FileCheck` expectations that verify accepted syntax, normalized printed form, exact byte encodings, and selected error behavior.

Important visible instruction families include `v_pack_b32_f16`, `v_perm_b32`, `v_permlane16_b32`, `v_permlanex16_b32`, `v_qsad_pk_u16_u8`, `v_readlane_b32`, `v_sad_*`, `v_sub*_co_u32`, `v_sub_nc_*`, `v_trig_preop_f64`, `v_writelane_b32`, `v_xad_u32`, `v_xor3_b32`, and `v_xor_b16`. The tests exercise VGPR, SGPR, SGPR-pair, special-register, literal, inline-constant, and modifier operands: `v255`, `s105`, `vcc_lo`, `vcc_hi`, `vcc`, `ttmp15`, `ttmp[14:15]`, `m0`, `exec_lo`, `exec_hi`, `exec`, `null`, `src_scc`, `-1`, `0.5`, `0xfe0b`, and `0xaf123456`.

The main configuration symbols are `GFX11`, `W32`, `W64`, `W32-ERR`, and `W64-ERR` check prefixes. The `v_sub_co_u32` and `v_subrev_co_u32` blocks are especially mode-sensitive: scalar carry-out operands such as `s6` are accepted under wave32 and rejected under wave64, while SGPR-pair carry-out operands such as `s[12:13]`, `vcc`, and `ttmp[14:15]` are accepted under wave64 and rejected under wave32. Error checks pin diagnostics to operand columns using `:[[@LINE-...]]:<column>:`.

The chunk depends on LLVM’s AMDGPU MC assembler, AMDGPU operand parser, VOP3 encoding logic, GFX11 instruction definitions, and `FileCheck` pattern matching. Literal operands add trailing 32-bit immediate words in little-endian order, visible in encodings such as `0x56,0x34,0x12,0xaf`.

Its integration role is regression coverage for AMDGPU VOP3 operand legality and binary encoding. It validates modifier bits such as `clamp`, `op_sel`, source absolute/negate forms, and output modifiers like `mul:2`, `mul:4`, and `div:2`.

Risks are mostly brittleness and coverage drift. Exact byte encodings make legitimate encoding-table changes require synchronized test updates. The many near-duplicate instruction patterns are easy to update inconsistently. Mode-specific diagnostics are column-sensitive, so formatting changes can break `W32-ERR`/`W64-ERR` checks even if assembler behavior is unchanged.

Study notes: treat each instruction block as a matrix over operand classes rather than as hand-written examples. The most important behavior is not the arithmetic semantics, but whether AMDGPU MC accepts the operand combination and emits the expected VOP3 encoding fields, literal words, modifier bits, and wave-size-specific carry-out operand form.
