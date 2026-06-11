# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo-match.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hilo-match.s`
Purpose: realistic mixed-mode hi/lo matching regression using hand-written code that calls `func1`-`func4`, mixes `%hi/%lo` references, and switches into `mips16`/`micromips` for `pdelt`. Important symbols include `hilo_match`, `var2`, `var5`, `var6`, and weak locals in multiple sections; risk is relocation-pair matching surviving reordering, mode switches, and long function bodies.
