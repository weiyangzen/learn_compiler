# Research: sources/binutils-gdb/opcodes/d30v-dis.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/d30v-dis.c`
- Purpose: D30V disassembler for both short and long instruction forms, including paired short instructions with issue-direction markers.
- Important symbols: `lookup_opcode` searches opcode and format tables by extracted opcode fields (`op1`, `op2`, `mod`); `extract_value` reconstructs operand fields and special 32-bit long immediates; `print_insn` formats mnemonic suffixes, ECC conditions, operands, reloc-sensitive addresses, and control-register forms; `print_insn_d30v` is the public entrypoint.
- Dependencies: Pulls tables and metadata from `opcode/d30v.h`/`d30v-opc.c`, plus i18n/error helpers from `opintl.h` and `libiberty.h`.
- Integration role: Runtime decoder for the declarative D30V opcode/format/operand tables. Selected by `disassemble.c` for `bfd_arch_d30v`.
- Risks: `lookup_opcode` depends on opcode-table grouping by `(op1, op2)` and format ordering. Control-register decoding uses an extra operand as an `id` selector and aborts on unexpected values. Long-vs-short selection depends on reading a second 32-bit word and checking `FM01`.
- Study notes: `show_ext == 2` triggers `.s`/`.l` suffix emission when an opcode has both short and long forms. PC-relative operands are handled per-operand, not just per-instruction, because relocation semantics differ within the same opcode family.
