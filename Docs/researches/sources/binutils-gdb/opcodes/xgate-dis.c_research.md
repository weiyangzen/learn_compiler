# Research: sources/binutils-gdb/opcodes/xgate-dis.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/xgate-dis.c`
- Purpose: XGATE disassembler that lazily builds a decode table from the opcode metadata, matches 16-bit opcodes, and prints operands according to shorthand constraint strings.
- Important symbols: `struct decodeInfo`, globals `decodeTable`, `initialized`, `previousOpName`, `perviousBin`, plus `print_insn`, `ripBits`, `macro_search`, and `find_match`; operand formats are keyed by strings like `XGATE_OP_TRI`, `XGATE_OP_REL9`, `XGATE_OP_IMM8`.
- Dependencies/config: driven by `xgate_opcodes` / `xgate_num_opcodes` from `opcode/xgate.h`, plus `libiberty` allocation and `disassemble_info` memory/address printers.
- Integration role, risks, study notes: initialization derives masks by parsing opcode format strings and asserts consistency against `bin_opcode`; alias/macro entries are filtered by `cycles_min != 0`; global previous-instruction state is used to reconstruct macro-style 16-bit immediates, which makes output context-sensitive and non-reentrant.
