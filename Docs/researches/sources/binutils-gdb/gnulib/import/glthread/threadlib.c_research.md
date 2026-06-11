# Research: sources/binutils-gdb/gnulib/import/glthread/threadlib.c

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/glthread/threadlib.c`
Implements runtime detection for whether POSIX threads are actually usable when `PTHREAD_IN_USE_DETECTION_HARD` is enabled. The key symbol is `glthread_in_use()`, with FreeBSD/DragonFly using `pthread_key_create` and Solaris/HP-UX style targets using a dummy `pthread_create`/`pthread_join` round trip. It depends on `config.h`, `pthread.h`, and the compile-time thread selection macros from `lock.h`’s ecosystem, and feeds the conditional macros there. Risk is that the detection is cached in unsynchronized statics and assumes thread creation or key creation cleanly distinguishes “linked with pthreads” from “not available”.
