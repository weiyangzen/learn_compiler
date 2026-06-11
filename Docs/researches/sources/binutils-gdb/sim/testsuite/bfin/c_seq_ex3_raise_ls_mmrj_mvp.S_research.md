# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_raise_ls_mmrj_mvp.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_raise_ls_mmrj_mvp.S`
Purpose: full EX3 combination test with interrupts, data loads, MMR reads, short jumps, reg moves, and grouped stack ops. Important symbols are `RAISE 2/5/6/7/8/9`, `loadsym p2, DATA`, `CSYNC`, and the `DATA` section contents; it integrates as a near-maximal late-pipeline stress case. Study note: compare against `c_seq_ex3_ls_mmrj_mvp.S` to isolate which final-state differences come only from handlers.
