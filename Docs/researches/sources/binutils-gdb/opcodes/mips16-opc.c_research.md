# Research: sources/binutils-gdb/opcodes/mips16-opc.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/mips16-opc.c`
- Purpose: defines MIPS16 operand decoding and the full `mips16_opcodes[]` table used by GNU opcodes for MIPS16/MIPS16e/MIPS16e2 assembly/disassembly matching.
- Important symbols: `decode_mips16_operand(char type, bool extended_p)` maps operand letters to `mips_operand` descriptors via macros from included headers; small register map tables (`reg_0_map`, `reg_29_map`, `reg_31_map`, `reg_m16_map`, `reg32r_map`) implement compressed-register encodings; `mips16_opcodes[]` carries mnemonic, operand string, match/mask, side-effect flags, ISA membership, ASE membership, and exclusions; `bfd_mips16_num_opcodes` exports table size.
- Configuration and encoding model: operand letters have different meanings depending on `extended_p`, so `EXTEND` changes immediate widths and PC-relative forms; shorthand flag macros (`WR_*`, `RD_*`, `SH`, `UBR`, `CBR`, `E2`, `E2MT`, ISA tags) compress a very dense ABI/decoder table.
- Dependencies and integration: depends on `opcode/mips.h` and `mips-formats.h` for operand-constructor macros, opcode structs, instruction flags, macro-op constants like `M_BEQ`, `M_DIV_3`, and ASE/ISA enums; this file is effectively data plus one operand decoder entrypoint consumed by the MIPS opcode layer.
- Risks: table order matters for aliases and fallback entries (`asmacro`, `extend` explicitly placed last); operand-character semantics are non-obvious and split between normal/extended paths; many entries are macros (`INSN_MACRO`) rather than encodable instructions, so users of the table must distinguish real encodings from assembler pseudos.
- Study notes: useful anchors are the operand-letter switch, the flag macro block, then opcode clusters for branches/jumps, loads/stores, MIPS16e additions, MT ASE additions, and final catch-all entries.
