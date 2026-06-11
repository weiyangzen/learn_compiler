# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/current-lwp-dead.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/current-lwp-dead.c`
Purpose: regression fixture for resuming after the currently selected LWP has exited. Important symbols: `do_clone`, `fn`, `fn_return`, `fn_exited`, `fn_return_reached`; raw `clone` without `CLONE_THREAD`. Integration role: selected/initial LWP dies before another clone reaches the breakpoint site. Risk: very ptrace-model-specific and Linux-only.
