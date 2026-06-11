# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-tls-hilo-match.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-tls-hilo-match.s`
Purpose: TLS-flavored hi/lo matching test for `%hi/%lo`, `%dtprel_hi/%lo`, and `%tprel_hi/%lo` with two different addends, across normal and `micromips`/`mips16` modes. Important symbols are `fun1`-`fun4`, `var1`-`var3`; risk is correct pairing and carry behavior for TLS relocations, which are more specialized than plain `%hi/%lo`.
