# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/siginfo-threads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/siginfo-threads.c`
Purpose: validates per-thread `siginfo_t` contents for targeted signals while GDB is stopped/resumed. Important symbols parallel `ia64-sigill.c`: `handler`, per-thread TID/flag sets, `/proc` readers, `tgkill`, `cleanup`. Integration role: after freezing the tracer, the inferior targets both worker TIDs with `SIGUSR1` and `SIGUSR2` and then verifies each thread saw both exactly once. Risks: Linux-specific syscall and `/proc` dependencies, and substantial timing/tracer-state sensitivity.
