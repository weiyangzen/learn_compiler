# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/c-zero-imm-64.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/c-zero-imm-64.s`
Purpose: RV64 compressed zero-immediate legality. Symbols/config: `.option arch, +c`, `addiw a6,a6,0`, `c.addiw a7,0`. Integration role: ensures zero immediate is valid for the RV64 `addiw` compressed form. Risks/study: pairs with other zero-imm compressed tests.
