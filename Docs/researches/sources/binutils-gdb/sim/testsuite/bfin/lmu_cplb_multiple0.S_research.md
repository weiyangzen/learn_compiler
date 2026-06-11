# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_cplb_multiple0.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_cplb_multiple0.S`
Exhaustive LMU/DCPLB multiple-hit exception matrix for DAG0 stores: it zeroes all DCPLB slots, aliases `DCPLB_ADDR0..14` to `0x10000000`, installs a generic `handler` on `EVT3`, then runs pairwise collision cases (`X0_1` through `X13_14`) that should report two CPLB-hit bits in `DCPLB_STATUS`. Key symbols are `WR_MMR*`, `RD_MMR`, `CHECKREG*`, `DMEM_CONTROL`, `DCPLB_*`, and labels such as `Xn_m`; the handler records `SEQSTAT`/fault address/status/`RETX`, clears the currently selected slot via `P2`, and retries with `RTX`. Integration-wise this is a simulator exception-model regression for overlapping data CPLBs; the main risks are the huge hand-unrolled stateful sequence, dependence on hard-coded label checks, and the fact that one bad cleanup or label move can invalidate later cases.
