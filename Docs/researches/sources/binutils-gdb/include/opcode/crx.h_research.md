# Research: sources/binutils-gdb/include/opcode/crx.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/crx.h`
- Purpose: CRX analogue of the CR16 metadata layer, covering general/user/coprocessor registers, operand types, instruction attributes, and opcode-table schema.
- Important symbols: register enums `reg` and `copreg`, argument enum `argtype`, operand enum `operand_type`, instruction-type and formatting flags (`ARITH_INS`, `COP_BRANCH_INS`, `REVERSE_MATCH`, `DISPUB4`, `CST4MAP`, `RELAXABLE`), and structs `operand_desc`, `inst`, `argument`, `ins`, `operand_entry`, `reg_entry`.
- Dependencies/configuration: assembler-only members in `ins` depend on `TC_CRX`. Most concrete tables are external (`crx_instruction`, `crx_regtab`, `crx_copregtab`, `crx_cst4_map`, etc.).
- Integration role: unifies mnemonic matching, operand placement, addressing-mode validation, and special CRX features like coprocessor registers and mapped 4-bit constants. The flags show the backend has to handle multiple encoding templates and displacement maps.
- Risks: attribute bits combine instruction classes and encoding quirks, so misuse of `CRX_INS_TYPE` vs raw flag checks can cause logic bugs. `regr` vs `regr8`, multiple displacement families, and `OP_UPPER_64KB` imply address-size rules that are easy to mishandle if only mnemonic is considered.
- Study notes: compared with CR16, CRX adds more architectural modes: user regs, coprocessor regs, constant mapping, and displacement-map variants. That is the main conceptual difference to track when reading table implementations.
