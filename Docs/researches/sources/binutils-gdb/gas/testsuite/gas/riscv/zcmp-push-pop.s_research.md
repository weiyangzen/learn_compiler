# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-push-pop.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-push-pop.s`
Purpose: comprehensive positive coverage for `Zcmp` prologue/epilogue compressed forms. Symbols/config: `target`; exercises ABI and numeric reg-list syntax, many legal `spimm` values, and all four instruction families (`push`, `pop`, `popret`, `popretz`). Dependencies/integration: validates parsing of register ranges, ABI aliases, and encoded stack adjustments. Risks/study: high combinational coverage but no labels/control flow; strong reference for allowed reg-list/size matrix.
