# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mode_user.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mode_user.S`
User-mode execution test that chains DSP, ALU, pointer, and shift operations after entering user mode via `RTI`. Handlers exist mainly to recover from any user-mode exceptions/interrupts, but the main body validates ordinary user-mode instruction execution and architectural register state. Risk is that the arithmetic sequence is dense; integration-wise it is more of a “user mode still executes normal instructions correctly” test than a pure mode-switch test.
