# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_mmrj_mvp.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex3_ls_mmrj_mvp.S`
Purpose: adds `JUMP.S` control transfers to the EX3 load/MMR baseline. Important symbols remain `DATA`, `0xFFE02034`, and the push/popmultiple scaffold; integration role is checking that late-stage loads and MMR reads are not corrupted by short jumps. Risk/study note: final `I2 = 2` shows the single `RAISE 6` path in this file still matters even though the dominant theme is load/MMR/jump interaction.
