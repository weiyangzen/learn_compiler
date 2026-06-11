# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_brcc_mvp.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_brcc_mvp.S`
Purpose: EX3-stage load/store plus conditional branch plus reg move/pushpop coverage. Important symbols are `loadsym p2, DATA`, `Rn = [ P1/P2 ]`, the `DATA` section in `MEM_DATA_ADDR_1`, and branch predicates on `CC`; it integrates as late-pipeline memory-path interaction coverage. Study note: several expected values come directly from `DATA`, so this file doubles as a load-path endianness/order sanity check.
