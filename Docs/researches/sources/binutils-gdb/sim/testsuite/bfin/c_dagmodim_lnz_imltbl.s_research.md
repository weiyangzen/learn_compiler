# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lnz_imltbl.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dagmodim_lnz_imltbl.s`
Purpose: register-modifier DAG test for `L!=0` and the under-base wrap case `I + M < B`, again including `BREV`. Symbols/config: distinct `B/L/M` values make the wrap path obvious in the checked addresses. Dependencies/integration: underflow-side complement to the previous `dagmodim` file. Risks/study notes: a strong study file for understanding how `BREV` interacts with circular addressing instead of acting as an independent transform.
