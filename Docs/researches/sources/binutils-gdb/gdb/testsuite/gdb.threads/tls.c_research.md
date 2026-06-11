# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/tls.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls.c`
Purpose: richer TLS test with three threads, per-thread computations, semaphores, and a cross-CU TLS reference. Important symbols: `__thread int a_thread_local`, `K::another_thread_local`, external `file2_thread_local`, `thread_local_val`, `another_thread_local_val`, semaphores `tell_main`/`tell_thread`, `spin`, `do_pass`. Dependencies/role: C++ source using pthreads and POSIX semaphores; threads compute deterministic TLS values, notify the main thread they are alive, and wait so GDB can inspect live TLS. Risks/study notes: semaphore waits handle `EINTR`; `function_referencing_file2_thread_local` and the external declaration are specifically for psymtab/symtab resolution coverage.
