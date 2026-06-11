# Research: sources/binutils-gdb/opcodes/mmix-opc.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/mmix-opc.c`
- Purpose: declares MMIX special-register names and the canonical `mmix_opcodes[]` opcode table shared by assembler/disassembler logic.
- Important symbols: `mmix_spec_regs[]` maps special-register numbers to architectural names like `rJ`, `rA`, `rBB`; macros `O(m)` and `Z(m)` generate match/lose masks for opcodes with all 8 bits significant or only bits 7..1 significant; `mmix_opcodes[]` stores mnemonic, match/lose masks, operand-class enum, and instruction type enum.
- Configuration and encoding model: operand classes (`OP(regs)`, `OP(regaddr)`, `OP(sync)`, etc.) abstract how lower bytes are interpreted; type aliases (`N`, `B`, `C`, `MB`, `MW`, `MT`, `MO`, `M`, `J`, `P`) classify control-flow and memory-reference behavior.
- Dependencies and integration: depends on `opcode/mmix.h` for structs, enums, constants like `GO_INSN_BYTE`, `SETL_INSN_BYTE`, `SWYM_INSN_BYTE`; uses `symcat.h` for `XCONCAT2`.
- Risks: ordering is semantically important, explicitly noted for groups that can all match one instruction; synonym entries such as `lda` after `addu` and `set` as a specialized `or` form rely on ordering so disassembly prefers the intended mnemonic.
- Study notes: this is the source of truth for both `get_opcode` constraint walking and register-name lookup in `mmix-dis.c`; the pseudo-op rows at the end are assembler-facing and not normal machine instructions.
