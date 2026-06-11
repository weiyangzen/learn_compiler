# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/sigstep-threads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/sigstep-threads.c`
Purpose: single-step-through-signal-handler test in a threaded process. Important symbols: `var`, `handler` with two step markers including recursive `tgkill`, `start`, `main-start`; dependencies raw `tgkill/gettid`. Integration role: both main and worker provoke `SIGUSR1`, letting GDB step inside the handler with concurrent thread context. Risk: Linux syscall dependence and deliberate recursive signal activity.
