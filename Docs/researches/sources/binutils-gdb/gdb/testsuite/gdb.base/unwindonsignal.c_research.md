# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unwindonsignal.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwindonsignal.c`
Signal-handling support program for unwind-on-signal tests. Key symbols are `gen_signal`, which sends `SIGABRT` to `getpid()`, and `stop_here`, a stable breakpoint site after resetting the signal mask with `sigprocmask(SIG_SETMASK, ...)`. It depends on POSIX signal APIs and integrates by letting GDB stop, hand-call `gen_signal`, and inspect post-signal unwinding; risk is platform variability around signal masks and delivery.
