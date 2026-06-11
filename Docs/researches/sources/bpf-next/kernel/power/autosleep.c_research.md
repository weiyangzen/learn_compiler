# Research: sources/bpf-next/kernel/power/autosleep.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/autosleep.c`
- Purpose: opportunistic suspend/hibernate loop driven by wakeup counts and a dedicated ordered workqueue.
- Important symbols: `autosleep_state`, `try_to_suspend()`, `queue_up_suspend_work()`, `pm_autosleep_set_state()`, `pm_autosleep_lock()/unlock()`, `pm_autosleep_init()`.
- Dependencies: wakeup-source accounting (`pm_get_wakeup_count`, `pm_save_wakeup_count`), suspend/hibernate entrypoints, and PM wakeup autosleep toggling.
- Integration role: when enabled, it requeues itself after each attempt and uses a dedicated wakeup source to guard state transitions.
- Risks and study notes: the file documents a lock-order hazard around `autosleep_lock`; callers without an active wakeup source must use `mutex_lock_interruptible()` semantics via `pm_autosleep_lock()`. Unknown wakeups trigger a half-second backoff to avoid suspend/wakeup thrashing.
