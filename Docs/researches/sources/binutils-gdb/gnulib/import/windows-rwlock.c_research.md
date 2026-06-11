# Research: sources/binutils-gdb/gnulib/import/windows-rwlock.c

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-rwlock.c`
Purpose: implements a read-write lock on native Windows using `CRITICAL_SECTION` plus per-waiter `Event` objects. It supports blocking and try variants for read and write locks, with writer preference.

Important symbols/configuration: helper waitqueue functions `glwthread_waitqueue_init`, `glwthread_waitqueue_add`, `glwthread_waitqueue_notify_first`, `glwthread_waitqueue_notify_all`; main APIs `glwthread_rwlock_*`. `runcount` encodes state: positive reader count, `0` unlocked, `-1` writer held.

Dependencies/integration: includes `"windows-rwlock.h"`, `<errno.h>`, `<stdlib.h>`, and Windows sync APIs. It undefines `CreateEvent` and rebinds to `CreateEventA` to avoid UNICODE dependence.

Integration role: this is the most elaborate Windows synchronization primitive in the subset and supplies gnulib’s rwlock backend where plain critical sections are insufficient.

Risks: dynamic allocation per waiter can fail; the code degrades to sleep/retry loops on allocation failure. Wait queues are manually managed circular arrays, so correctness depends on careful offset/count invariants. Unlock assumes callers follow rdlock/wrlock discipline; unexpected states abort.

Study notes: writer preference is explicit: readers block if any writer is queued. The event queue bookkeeping is the key part to trace.
