# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-addr.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-addr.c`
Purpose: test that `siginfo_t.si_addr` reports the faulting address. `main` mmaps a `PROT_NONE` page into global `p`, installs an `SA_SIGINFO` SIGSEGV handler, and writes to `p`; the handler compares `info->si_addr` to `p`, calls `pass()` if equal, then `_exit(0)`. Risk/study note: depends on `mmap`/signal semantics and intentionally exits from the handler.
