# Research: sources/binutils-gdb/include/opcode/pru.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/pru.h`
- Full PRU instruction-definition framework: opcode metadata, instruction formats, register descriptors, field masks/shifts, format-specific subopcodes, and match macros.
- Important symbols: `enum pru_core_revision`, `enum overflow_type`, `enum opcode_format_type`, `enum pru_instr_type`, `struct pru_opcode`, macro flags `PRU_INSN_MACRO` and `PRU_INSN_LDI32`, `struct pru_reg`, field helpers `GET_INSN_FIELD`/`SET_INSN_FIELD`, many `OP_MASK_*`/`OP_SH_*` macros, and match macros like `OP_MATCH_ADD`, `OP_MATCH_XIN`, `OP_MATCH_QBGT`, `OP_MATCH_LBBO`.
- Dependencies: `bfd.h`; external tables `pru_opcodes[]`, `pru_regs[]`, and `pru_find_opcode`.
- Integration role: assembler, disassembler, simulator, and overflow diagnostics all share this header. Comments explicitly tie `pru_instr_type` to simulator indexing and `overflow_msg` to relocation/fixup reporting.
- Risks: many instruction meanings are encoded in operand-letter DSL strings; multiple format families share generic fields, so wrong mask/match combinations can silently misdecode; `LDI32` being the only 64-bit-emitting macro is a special-case that downstream code must honor.
- Study notes: start with `struct pru_opcode`, then the operand-letter comment, then the format/match macro families. The header is well organized around format types.
