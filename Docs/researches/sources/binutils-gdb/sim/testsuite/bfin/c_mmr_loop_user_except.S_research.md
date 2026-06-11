# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mmr_loop_user_except.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_loop_user_except.S`
User-mode negative test for MMR reads. After bootstrapping vectors and entering user mode, it loops over `0xFFE02034`-area accesses that should fault; the exception handler advances `RETX` and mutates `R4..R7`, so successful completion proves exception delivery and resume. Integration role is protection-model coverage: user code cannot freely read these MMRs.
