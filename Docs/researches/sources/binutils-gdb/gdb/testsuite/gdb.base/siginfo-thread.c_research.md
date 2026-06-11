# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-thread.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-thread.c`
Purpose: thread-origin SIGSEGV `siginfo_t` test. It sets up a protected mapping and `SA_SIGINFO` handler, then starts `segv_thread` via `pthread_create`; the thread faults by writing through `ptr`, and the handler copies `siginfo_t` fields into locals before `_exit(0)`. Risk/study note: useful for checking thread attribution and signal delivery context.
