# Research: sources/binutils-gdb/gnulib/import/m4/lock.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/lock.m4`
Purpose: detect thread-lock primitives needed by gnulib lock abstractions. Important symbols: `gl_LOCK`, `HAVE_PTHREAD_RWLOCK`, `HAVE_PTHREAD_MUTEX_RECURSIVE`, `gl_PTHREAD_RWLOCK_RDLOCK_PREFER_WRITER`, `gl_PREREQ_LOCK`. Dependencies: `gl_THREADLIB`, `<pthread.h>`, and the separate rwlock fairness probe macro. Integration role: configures whether `lib/glthread/lock.c` can use native rwlocks and recursive mutexes. Risks: runtime properties are partially inferred from compile-time presence; OSF/1, old macOS, and FreeBSD 4 are explicitly treated as broken despite declarations existing. Study notes: this macro is small but important because later locking code assumes these defines accurately capture both API availability and semantic usability.
