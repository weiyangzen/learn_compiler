# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-tls-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-tls-1.s`
Purpose: positive non-PIC TLS relocation fixture covering `GD`, `TPOFF`, `TPOFF16`, and `IE`. It uses local TLS symbol `x` plus externals in immediate, indexed, and three-operand forms. Study note: some forms are “questionable PIC semantics” but intentionally accepted by GAS.
