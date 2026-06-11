# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-ld.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-ld.s`
Purpose: compressed 64-bit load/store syntax coverage. Symbols/config: `ld/sd` with both `(reg)` and `0(reg)` forms, covering compressed classes labeled in comments as `Cl/Cn/CN`. Integration role: verifies parser equivalence of no-offset and zero-offset syntax and compression class selection. Risks/study: comments name internal operand classes.
