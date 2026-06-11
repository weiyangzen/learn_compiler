# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-ifetch.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-ifetch.S`
Purpose: ensure `RETX` points to the excepting fetch/control-transfer instruction itself, not to its misaligned target. The user-side blocks `_i_rts`, `_i_jump`, `_i_jump_off`, and `_i_call` deliberately create bad return/jump/call targets, while `_evtx` checks `RETX == R6` and then rewrites `RETX = R5` to continue to the next case. This is a precise control-flow exception regression, especially relevant for indirect branches.
