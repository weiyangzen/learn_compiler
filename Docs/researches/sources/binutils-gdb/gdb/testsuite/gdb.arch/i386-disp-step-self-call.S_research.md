# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-disp-step-self-call.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-disp-step-self-call.S`
Purpose: minimal assembly payload for the self-call displaced-step case. `test_call` immediately `call`s itself, then has a dead `call unreachable`; `test_ret_end` marks a later location used by the test driver. Integration is direct with `i386-disp-step-self-call-alarm.c`; risk is intentional non-termination unless GDB redirects execution correctly.
