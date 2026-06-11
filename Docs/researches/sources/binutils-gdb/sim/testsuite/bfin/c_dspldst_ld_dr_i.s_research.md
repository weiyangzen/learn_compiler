# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_i.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_i.s`
- Purpose: baseline aligned word-load test from address regs `I0-I3` without pointer modification.
- Key items: `loadsym` seeds four tables, `R? = [Ix]` loads repeat in different register permutations, and `.data` sections hold predictable incrementing patterns.
- Integration/risk/study: isolates plain data-register load semantics and alignment; no post-modify, circular addressing, or exception behavior is exercised.
