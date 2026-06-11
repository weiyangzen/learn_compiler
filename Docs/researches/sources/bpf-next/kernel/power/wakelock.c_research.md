# Research: sources/bpf-next/kernel/power/wakelock.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/wakelock.c`
- Purpose: userspace-managed wakeup-source registry compatible with Android-style wake locks, exposed through `/sys/power/wake_lock` and `/sys/power/wake_unlock` via `main.c`.
- Important symbols: `struct wakelock`, `pm_show_wakelocks()`, `pm_wake_lock()`, `pm_wake_unlock()`, `wakelock_lookup_add()`, optional GC helpers under `CONFIG_PM_WAKELOCKS_GC`.
- Dependencies: wakeup-source core, rbtrees for name lookup, optional LRU garbage collection, workqueues, and capability checks (`CAP_BLOCK_SUSPEND`).
- Integration role: lets userspace create, activate, timeout, release, and enumerate wakeup blockers that participate in the PM wakeup framework.
- Configuration and interfaces: optional caps on number of wakelocks via `CONFIG_PM_WAKELOCKS_LIMIT`; optional garbage collection via `CONFIG_PM_WAKELOCKS_GC`.
- Risks and study notes: names are the stable key and lookups are exact-length comparisons; unlock of an unknown name returns an error instead of silently creating it; GC only removes inactive locks older than the configured age and runs lazily after enough unlock activity.
