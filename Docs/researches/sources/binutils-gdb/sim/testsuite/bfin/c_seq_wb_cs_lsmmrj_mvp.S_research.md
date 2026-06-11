# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_cs_lsmmrj_mvp.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_cs_lsmmrj_mvp.S`
Purpose: writeback-stage stress test that wraps the load/MMR/jump/move/pushpop pattern in frequent `CSYNC`. Important symbols are the repeated `CSYNC` barriers before loads and MMR reads, plus the same `DATA` source and `0xFFE02034` MMR address; it integrates as fence/writeback ordering coverage. Risk/study note: because the body is barrier-heavy, failures here often indicate ordering bugs rather than pure execution bugs.
