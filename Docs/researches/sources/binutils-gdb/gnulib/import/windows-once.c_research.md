# Research: sources/binutils-gdb/gnulib/import/windows-once.c

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-once.c`
Purpose: implements once-only initialization on Windows, analogous to `pthread_once`. It ensures `initfunction` runs once and other threads wait until completion.

Important symbols/configuration: `glwthread_once` uses `glwthread_once_t` fields `inited`, `started`, and `lock`; state starts at `{-1, -1}`. The first thread initializes the critical section, enters it, sets `inited = 0`, runs the callback, then sets `inited = 1`.

Dependencies/integration: includes `"windows-once.h"` and `<stdlib.h>` for `abort()`. This is the Windows backend for one-time initialization in gnulib threading support.

Risks: protocol depends on `inited` state meanings `-1/0/1`; incorrect manual initialization would break it. Waiting threads spin with `Sleep(0)` while the critical section object itself is still being set up. Abort on unexpected state makes failures loud but non-recoverable.

Study notes: the lock is both a publication barrier and a wait point after the first thread starts initialization.
