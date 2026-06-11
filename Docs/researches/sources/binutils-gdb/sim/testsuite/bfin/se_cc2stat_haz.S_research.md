# Research: sources/binutils-gdb/sim/testsuite/bfin/se_cc2stat_haz.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_cc2stat_haz.S`
Purpose: exercises hazards where a `cc2stat`-style producer (`CC = AV0`) is immediately consumed by ALU ops, branches, `TESTSET`, or another CC-writing DAG compare, with variants where the producer is killed by `EXCPT 3`. Important symbols are the labeled scenario blocks in `MAIN_CODE`, `CHECKREG` assertions on `R3`, accumulators, and memory, and the supervisor/user bootstrap shared across many sequencer tests. Dependencies include `symtable.inc`/`mmrs.inc` for `DATA_ADDR_*` and MMR setup; study risk is that there are two `dbg_pass` sites, so the later `TESTSET`/DAG cases appear unreachable in a literal reading, which is worth verifying before treating those later checks as active coverage.
