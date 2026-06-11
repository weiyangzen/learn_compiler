# Research: sources/binutils-gdb/gnulib/import/windows-rwlock.h

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-rwlock.h`
Purpose: declares the Windows rwlock data structures and API. It defines both the circular-array wait queue type and the lock struct.

Important symbols/configuration: `glwthread_carray_waitqueue_t`, `glwthread_rwlock_t`, `GLWTHREAD_RWLOCK_INIT`, and the six API declarations. `glwthread_rwlock_t` contains an init guard, a protecting `CRITICAL_SECTION`, reader/writer wait queues, and `int runcount`.

Dependencies/integration: includes `<windows.h>` and `"windows-initguard.h"`. Used by `windows-rwlock.c` and any gnulib consumer needing rwlocks on Windows.

Risks: the struct owns dynamically allocated queue arrays but the API exposes only opaque lifecycle by convention, not by type hiding. As with the other Windows headers, macro initialization only primes lazy init.

Study notes: the header comment explains why events are required: plain locks alone cannot express rwlock wakeup policy here.
