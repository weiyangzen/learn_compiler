# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo.s`
Purpose: 32-bit counterpart to `mips-hilo-n64.s`, using `%hi/%lo` pairs for address formation and memory references over literals, symbols, and addends. Integration role is foundational relocation-pair testing for classic MIPS `lui/addiu` and `lui/lw` sequences; risk is `%hi` carry adjustment and symbol-size independence.
