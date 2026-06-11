# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_dec_raise_pushpop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_dec_raise_pushpop.S`
Purpose: DEC-stage sequencer coverage for `RAISE` plus grouped push/popmultiple without extra regmove pressure. Important symbols are the repeated interrupt injections and the shared operating-environment boot/IVT scaffold; it depends on the same include stack as the other `.S` sequencer files. Study note: because the body is simpler than AC/EX variants, it is a good control when checking whether a bug belongs to interrupt handling or to simultaneous regmove interaction.
