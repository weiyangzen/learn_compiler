# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/nsintrall.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/nsintrall.c`
Older non-stop interrupt-all testcase with multiple threads plus one thread executed on the main thread stack. Key symbols are global `args`, `NUM`, `thread_function`, and the direct `thread_function((void *)0)` call after `pthread_create` calls. Depends on pthreads and `usleep`. Risk/study: it intentionally mixes real threads and a synchronous call path, and it leaks/ignores errors because debugger event behavior, not app correctness, is under test.
