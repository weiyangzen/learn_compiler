# Research: sources/binutils-gdb/gdb/testsuite/lib/read1.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/testsuite/lib/read1.c`
Purpose: `LD_PRELOAD`-style wrapper around `read(2)` to simulate hostile terminal I/O for tests. Important symbols/config: env vars `READMORE_METHOD`, `READMORE_SLEEP`, `READMORE_LOG`; compile-time `READMORE` switches between single-byte mode and two “read more” behaviors; `read2 = dlsym(RTLD_NEXT, "read")` resolves the real syscall wrapper. Dependencies: `dlfcn`, `isatty`, `usleep`, `errno`, stdio logging. Integration: lets the testsuite provoke partial reads, delayed reads, and retry/error handling on terminal-backed input without changing GDB itself. Risks/study notes: only intercepts tty FDs, uses static lazy init with no synchronization, explicitly rewrites `LD_PRELOAD`, and method 2 has nuanced error folding (`EAGAIN`, `EWOULDBLOCK`, `EIO`) that can hide later failures once some bytes were read.
