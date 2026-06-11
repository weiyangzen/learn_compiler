# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/slow-waitpid.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/slow-waitpid.c`
Purpose: LD_PRELOAD interposer library that slows selected `waitpid`/`sigsuspend` behavior to emulate a sluggish kernel. Important symbols: cached wait-status struct, `should_skip_waitpid`, `real_waitpid`, `send_sigchld_thread`, overridden `waitpid`, `real_sigsuspend`, overridden `sigsuspend`; dependencies `dlsym(RTLD_NEXT)`, signals, detached pthreads. Integration role: ABI/tooling relevant because it alters libc call behavior seen by GDB rather than the inferior. Risks/study notes: Linux/glibc-centric, only caches one status, uses process-directed `SIGCHLD`, and is intentionally invasive.
