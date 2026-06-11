# Research: sources/bpf-next/kernel/locking/mutex.h

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/mutex.h`
- Purpose: private non-RT mutex internals shared by `mutex.c`, mainly waiter structure, owner-bit encoding, and debug hook declarations.
- Important symbols/config: `struct mutex_waiter`; flag definitions `MUTEX_FLAG_WAITERS/HANDOFF/PICKUP`; `__mutex_owner()` strips low flag bits from `lock->owner`; `get_task_blocked_on()` wraps blocked-on inspection under `blocked_lock`.
- Dependencies: depends on public `linux/mutex.h`, scheduler task/blocking helpers, and optional `CONFIG_DEBUG_MUTEXES` debug callbacks.
- Integration role: establishes the ABI contract for `lock->owner` bit packing that `mutex.c` fastpaths and slowpaths rely on.
- Risks: any mismatch between flag definitions here and atomic owner manipulation in `mutex.c` would corrupt ownership state; `__mutex_owner()` is explicitly internal and unsafe for casual external use.
- Study notes: read this before `mutex.c`; it explains why owner pointers can carry state bits and why waiter management lives on blocked tasks’ stacks.
