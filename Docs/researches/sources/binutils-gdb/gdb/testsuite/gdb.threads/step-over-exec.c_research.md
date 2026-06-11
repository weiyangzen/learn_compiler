# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-exec.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-exec.c`
Purpose: step-over while either leader or other thread calls `execve` via a wrapper syscall helper. Important symbols: compile-time exclusivity check for `LEADER_DOES_EXEC` vs `OTHER_DOES_EXEC`, `argv0`, barrier, `do_the_exec`, `my_execve` from `my-syscalls.h`. Integration role: same source supports two scenarios, with the non-execing thread surviving long enough to test debugger handoff. Risk: behavior depends on compile-time macros and sibling `-execd` binary naming.
