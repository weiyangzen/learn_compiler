# Research: sources/binutils-gdb/sim/testsuite/bfin/dbg_brtkn_nprd_src_kill.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_brtkn_nprd_src_kill.S`
This is the complementary trace-buffer test for branches that are taken but not predicted. The structure mirrors the previous file, but the branch is `IF CC JUMP 4` without the `(BP)` prediction hint, so the simulator must record source PCs for late-killed taken branches. It shares the same heavy dependence on operating mode, exact exception cause decoding, and `TBUF` readout behavior.
