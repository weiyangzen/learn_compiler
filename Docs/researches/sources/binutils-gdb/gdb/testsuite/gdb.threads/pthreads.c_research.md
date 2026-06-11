# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/pthreads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pthreads.c`
Purpose: long-running general pthreads demo/regression with main plus two worker threads repeatedly hitting `common_routine`. Important symbols: `verbose`, `common_routine`, `thread1`, `thread2`, `foo`, `print_error`; dependencies `pthread_attr_setscope`, sleeps, strerror. Integration role: broad legacy thread debugging surface with shared statics, function frames, and lots of repeated scheduling points. Risks: very long runtime loops and some unused state (`full_coverage`, `hits`) that exists mainly for debugger inspection.
