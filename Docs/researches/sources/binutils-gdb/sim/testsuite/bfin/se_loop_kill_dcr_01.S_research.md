# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_kill_dcr_01.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_kill_dcr_01.S`
This is a second decrement-kill matrix very close to `se_loop_kill_dcr.S`, but its EX3-kill family uses a taken conditional branch (`CC = R0; IF CC JUMP 2`) instead of `CSYNC`. That makes it a complementary coverage point for control-flow kills versus serialization kills while keeping the same loop-stage taxonomy and labeling scheme. Study note: the file is best read as a scenario catalog; there are still no explicit data checks.
