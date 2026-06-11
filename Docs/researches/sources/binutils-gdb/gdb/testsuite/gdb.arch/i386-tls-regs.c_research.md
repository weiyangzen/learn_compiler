# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-tls-regs.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-tls-regs.c`
Purpose: TLS-register/core-dump testcase for i386. It uses `__thread int local_var`, a `pthread_barrier_t`, a worker thread that sets thread-local state, and `crash_func`/`spin_forever` controlled by volatile globals to either `abort()` or wait for debugger attachment. Dependencies are pthreads, TLS, and libc; integration role is checking GDB visibility of thread-local state/registers in live and core contexts. Risk/study note: the barrier guarantees both threads have initialized `local_var` before the crash path.
