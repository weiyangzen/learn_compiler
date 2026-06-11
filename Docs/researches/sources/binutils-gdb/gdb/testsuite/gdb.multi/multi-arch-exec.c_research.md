# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-arch-exec.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-arch-exec.c`
Threaded exec testcase for architecture-switch/follow-exec behavior. It rewrites `argv[0]` from `multi-arch-exec` to `multi-arch-exec-hello`, uses a `pthread_barrier_t` to ensure both main and worker are resumed before `execl`, and loops in the worker. Depends on pthreads, path/string libc, and `execl`. Risk is filename-length sensitivity and synchronization brittleness, though the barriers are there to minimize ptrace races.
