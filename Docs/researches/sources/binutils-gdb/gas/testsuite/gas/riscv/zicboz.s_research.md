# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zicboz.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicboz.s`
Purpose: positive coverage for `cbo.zero` with legal zero-valued address expressions. Symbols/config: `target`; uses `0(x1)`, `(x30)`, and arithmetic expressions folding to zero. Dependencies/integration: validates folded-expression acceptance in zero-offset-only forms. Risks/study: narrow but useful semantic pair with the fail file.
