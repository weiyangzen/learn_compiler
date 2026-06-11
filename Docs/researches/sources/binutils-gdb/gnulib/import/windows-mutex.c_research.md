# Research: sources/binutils-gdb/gnulib/import/windows-mutex.c

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-mutex.c`
Purpose: implements plain mutex operations on native Windows using `CRITICAL_SECTION`, with lazy initialization guarded by `glwthread_initguard_t`. The API mirrors POSIX-style `init/lock/trylock/unlock/destroy` with errno-like return codes.

Important symbols/configuration: `glwthread_mutex_init`, `glwthread_mutex_lock`, `glwthread_mutex_trylock`, `glwthread_mutex_unlock`, `glwthread_mutex_destroy`. Lock/trylock use `InterlockedIncrement`/`InterlockedDecrement` plus `Sleep(0)` spin-yield while another thread finishes initialization.

Dependencies/integration: includes `"windows-mutex.h"`, `<errno.h>`, and transitively Windows threading APIs. This is the implementation backing gnulib’s Windows mutex abstraction.

Risks: lazy init is race-sensitive by design, though the protocol is simple. Waiting uses `Sleep(0)` busy-yield rather than an event, so cold-start contention can waste CPU. Destroy only checks `guard.done`, not ownership/contenders, so misuse is possible if higher layers do not serialize lifecycle.

Study notes: focus on the guard protocol first; the actual mutex body is just a `CRITICAL_SECTION`.
