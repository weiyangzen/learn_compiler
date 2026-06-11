# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zfhmin-d-insn-class-fail.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfhmin-d-insn-class-fail.s`
Purpose: negative regression for extension-class diagnostics rather than operand parsing. Symbols/config: single `fcvt.d.h fa0, fa1` plus comment explaining that extension failure should happen before operand-class complaints. Dependencies/integration: tests diagnostic precedence in the assembler. Risks/study: important for user-facing error quality, not opcode breadth.
