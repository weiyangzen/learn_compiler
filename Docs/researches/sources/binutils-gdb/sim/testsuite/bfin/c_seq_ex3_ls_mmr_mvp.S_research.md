# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_mmr_mvp.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_mmr_mvp.S`
Purpose: baseline EX3 memory-stage test that mixes loads from `DATA` with MMR reads, reg moves, and grouped popmultiple, but without extra control-flow redirection. Important symbols are `loadsym p2, DATA`, `0xFFE02034`, and the explicit `CSYNC` fences; it integrates as the non-branch baseline for EX3 load/MMR interaction. Study note: `R0` and later `R2` pick up successive `.dd` entries, so the data section is part of the observable contract.
