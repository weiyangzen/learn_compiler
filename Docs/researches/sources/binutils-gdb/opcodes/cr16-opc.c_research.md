# Research: sources/binutils-gdb/opcodes/cr16-opc.c

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cr16-opc.c`
- Purpose: Declarative CR16 opcode/register/operand database shared by assembler and disassembler logic.
- Important symbols: `cr16_instruction[]` is the main opcode table, built with many macros (`ARITH_*`, `SHIFT_*`, `BRANCH_*`, `LD_REG_INST`, `ST_REG_INST`, etc.). Supporting tables are `cr16_regtab`, `cr16_regptab`, `cr16_pregtab`, `cr16_pregptab`, `cr16_b_cond_tab`, `cr16_optab`, `cr16_traps`, and `cr16_no_op_insn`.
- Dependencies: `opcode/cr16.h` for types/flags/enums, `symcat.h` for token concatenation/stringification helpers, and `libiberty.h` for `ARRAY_SIZE`.
- Integration role: this file is the source of truth for CR16 instruction encoding shapes: mnemonic, size in words, fixed opcode bits, operand kinds, register namespaces, and condition/trap spellings. `cr16-dis.c` decodes against it rather than hardcoding the ISA.
- Risks: the dense macro style compresses repetition but hides exact encodings and makes local edits error-prone. Semantics are split between table metadata and decoder special cases, so adding a new operand flavor may require synchronized changes outside this file. Ambiguity resolution depends on table order and exact match widths.
- Study notes: `cr16_optab` is the compact bridge between abstract operand ids and runtime decoding: each entry carries bit width, argument category, and flags such as signed/unsigned/escaped. Understanding CR16 decoding starts with mapping `instruction->operands[*].op_type` through `cr16_optab`.
