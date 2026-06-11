# Research: sources/binutils-gdb/gnulib/import/windows-recmutex.c

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/windows-recmutex.c`
Purpose: implements a recursive mutex on Windows. Although `CRITICAL_SECTION` is recursive on Windows, this code maintains its own owner/depth bookkeeping instead of relying on that property.

Important symbols/configuration: `glwthread_recmutex_init`, `lock`, `trylock`, `unlock`, `destroy`; fields `owner` and `depth`; returns `EAGAIN` on recursion-depth wraparound, `EPERM` on non-owner unlock, `EBUSY` on destroy while owned. Initialization again uses `glwthread_initguard_t`.

Dependencies/integration: includes `"windows-recmutex.h"` and `<errno.h>`. Forms gnulib’s Windows recursive-mutex primitive.

Risks: owner tracking uses thread IDs (`DWORD`), so correctness assumes no ambiguous reuse during object lifetime. Manual recursion accounting must stay consistent with `CRITICAL_SECTION`; code avoids nested `EnterCriticalSection` for the same owner and only releases when depth reaches zero.

Study notes: this is “recursive mutex by policy” layered atop a plain critical section, not by delegating recursion semantics to Windows.
