# Research: sources/binutils-gdb/sim/testsuite/bfin/se_kill_wbbr.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_kill_wbbr.S`
Purpose: stress kill behavior around writeback/branch-return style instructions by raising nearly every event class during reset and giving each ISR an odd post-return instruction sequence (`IF !CC JUMP`, `CSYNC`, nested `RTI`/`RTN`/`RTX`/`RTE`). The file sets `RETS = USER_CODE`, raises interrupts/exceptions 2 and 5–15 in sequence, then finally RTIs to user code, so the test is about robust unwinding and pipeline kill semantics rather than register results. Study note: this is intentionally pathological control flow, and success is only reaching `dbg_pass`.
