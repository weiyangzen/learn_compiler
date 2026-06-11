# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-nonzero-reg.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-nonzero-reg.s`
Purpose: compressed instruction zero-register restrictions. Symbols/config: `.option arch, +c`, `c.addiw x0, 10`, `c.jr x0`. Integration role: likely negative or hint-class validation for instructions that disallow x0. Risks/study: tests operand legality more than codegen.
