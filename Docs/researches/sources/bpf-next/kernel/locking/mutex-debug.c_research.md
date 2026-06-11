# Research: sources/bpf-next/kernel/locking/mutex-debug.c

Source group: `group-003920-692d805656d2`
Grouped report: `Docs/researches/groups/group-003920-692d805656d2_research.md`

## `sources/bpf-next/kernel/locking/mutex-debug.c`
- Purpose: debug-side helpers for mutex internals plus managed-device cleanup support.
- Important symbols: `debug_mutex_lock_common()` initializes a waiter with poison values and self-pointer magic; `debug_mutex_wake_waiter()`, `debug_mutex_add_waiter()`, `debug_mutex_remove_waiter()`, `debug_mutex_unlock()`, and `debug_mutex_free_waiter()` validate list/task/blocking invariants under `DEBUG_LOCKS_WARN_ON`.
- Dependencies/integration: relies on `mutex.h` internals, `lockdep_assert_held(&lock->wait_lock)`, and scheduler helpers like `get_task_blocked_on()`. `debug_mutex_init()` sets `lock->magic = lock`, while `mutex_destroy()` clears `magic` after verifying the mutex is unlocked.
- Device-managed integration: `__devm_mutex_init()` registers `devm_mutex_release()` so a device-managed mutex is destroyed automatically on cleanup.
- Risks/study notes: these checks are lightweight invariant guards, not the mutex algorithm itself. Several functions assume `wait_lock` is already held, so they are coupled to the internal mutex wait-queue protocol. `mutex_destroy()` only marks unusable state; callers must ensure no concurrent users remain.
