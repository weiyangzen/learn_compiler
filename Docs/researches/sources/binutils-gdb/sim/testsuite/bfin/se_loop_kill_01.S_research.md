# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_kill_01.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_kill_01.S`
This variant of `se_loop_kill.S` changes some loop-boundary setup ordering, notably pushing `LT/LB` values on the stack and restoring them around an exception before `LC0 = P0`. The same core purpose remains: verify that exceptions kill in-flight loop-register and `LSETUP` updates across several stage/stall positions for both loop banks. Study note: comparing it against `se_loop_kill.S` is useful because the deltas isolate sensitivity to write ordering rather than to the exception patterns themselves.
