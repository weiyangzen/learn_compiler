# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-add-addi.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-add-addi.s`
Purpose: compressed-instruction alias choice under `+c`. Symbols/config: `.option arch, +c`, `addi a2, zero, 1`, `add a0, zero, a1`. Integration role: checks whether canonical instructions compress to `c.li`/`c.mv`-style encodings. Risks/study: minimal relaxation/compression fixture.
