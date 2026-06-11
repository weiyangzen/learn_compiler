# Research: sources/binutils-gdb/gnulib/import/windows-initguard.h

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-initguard.h`
Purpose: defines a minimal lazy-initialization guard used by the Windows mutex/rwlock wrappers. It is effectively a small state object for one-time initialization of lock internals.

Important symbols/configuration: `glwthread_initguard_t` has `volatile int done` and `volatile LONG started`; `GLWTHREAD_INITGUARD_INIT` initializes it to `{ 0, -1 }`. `WIN32_LEAN_AND_MEAN` trims Windows headers.

Dependencies/integration: depends only on `<windows.h>`. It is embedded in `glwthread_mutex_t`, `glwthread_recmutex_t`, and `glwthread_rwlock_t`.

Risks: relies on `InterlockedIncrement` protocols implemented in users of the struct; correctness depends on all callers honoring the same state machine. `volatile` alone is not a full synchronization model, so the actual Windows interlocked and critical-section calls are the real ordering mechanism.

Study notes: this is the shared primitive behind lazy lock initialization throughout the Windows gnulib threading shim.
