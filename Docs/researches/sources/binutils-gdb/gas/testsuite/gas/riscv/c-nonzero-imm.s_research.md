# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-nonzero-imm.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-nonzero-imm.s`
Purpose: checks zero vs nonzero handling for `c.nop`. Symbols/config: `.option arch, +c`, `c.nop 0`, `c.nop 1`. Integration role: validates both exact canonical nop and hint-immediate form. Risks/study: tiny compressed immediate semantics fixture.
