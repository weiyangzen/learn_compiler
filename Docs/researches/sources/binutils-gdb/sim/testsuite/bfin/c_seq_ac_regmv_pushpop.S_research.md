# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_regmv_pushpop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ac_regmv_pushpop.S`
Purpose: baseline for the previous AC-stage test with the `RAISE` instructions commented out, leaving only register moves and push/popmultiple. It uses the same operating-environment harness and stack/move patterns, but final `I*` checks remain zero because no handler should run. Integration role is differential debugging: compare against the raise-enabled variants to isolate interrupt-induced state changes.
