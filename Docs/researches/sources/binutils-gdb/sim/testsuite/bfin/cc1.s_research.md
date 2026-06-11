# Research: sources/binutils-gdb/sim/testsuite/bfin/cc1.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cc1.s`
This test covers `BITTST` feeding `CC` and conditional branches. It walks three bit probes on `R0`, using taken/not-taken `IF !CC JUMP` paths to confirm bit 2 and bit 12 are set while bit 1 is clear, and then validates the resulting arithmetic state with `DBGA`. Integration role: a compact branch-on-condition regression over bit-test-produced `CC`.
