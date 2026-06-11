# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-new-thread-event.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-new-thread-event.c`
Purpose: verifies GDB preserves clone events even for unknown/non-`CLONE_THREAD` children. Important symbols: `tkill`, `local_gettid`, `fn`, raw `clone`, `waitpid(__WALL)`; dependencies Linux syscalls. Integration role: child immediately signals itself with `SIGUSR1`, producing a trace-stop-worthy event. Risk/study note: comments clarify this is deliberately “thread-like” in ptrace terms but actually a new thread group.
