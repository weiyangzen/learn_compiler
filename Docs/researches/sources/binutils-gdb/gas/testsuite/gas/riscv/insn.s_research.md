# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/insn.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/insn.s`
Purpose: positive sweep for `.insn` directive forms, covering R/I/S/B/U/J, compressed formats, opcode name aliases, vector/custom opcodes, raw literals, and very wide literal encodings. Important symbols are `target`, symbolic opcodes like `OP_VE`, and mixed GPR/FPR operands to validate type handling. Integration role is custom-instruction authoring support; risk is parser ambiguity, operand-type acceptance bugs, or width-selection mistakes.
