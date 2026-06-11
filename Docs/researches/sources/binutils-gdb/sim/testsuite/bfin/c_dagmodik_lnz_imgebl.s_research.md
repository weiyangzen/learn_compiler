# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lnz_imgebl.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodik_lnz_imgebl.s`
Purpose: tests DAG immediate modify instructions with nonzero length (`L!=0`) in the wrap case where `I + step >= B + L`. Symbols/config: initializes `I*`, `B*`, `L*`, `M*`, then uses repeated `I += 2/4` and `I -= 2/4` to observe wraparound. Dependencies/integration: core simulator regression for circular-buffer addressing with literal increments, not register increments. Risks/study notes: study this file for wrap math; the expected values show how the hardware folds addresses back into the `[B, B+L)` window.
