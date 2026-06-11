# Research: sources/bpf-next/kernel/locking/qspinlock_stat.h

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/qspinlock_stat.h`
- Purpose: optional lock event accounting for qspinlock, especially PV qspinlock latency and hash-hop metrics.
- Important symbols/config: `lockevent_read()`, per-CPU `pv_kick_time`, `lockevent_pv_hop()`, wrappers `__pv_kick()` and `__pv_wait()`. Entire file is gated by `CONFIG_LOCK_EVENT_COUNTS`, with extra content under `CONFIG_PARAVIRT_SPINLOCKS`.
- Dependencies: depends on `lock_events.h`, scheduler clock, per-CPU counters, debugfs/proc-style file reading helpers, and PV hooks.
- Integration role: instruments the PV slowpath without changing locking semantics, mainly by wrapping `pv_kick` and `pv_wait`.
- Risks: metric meanings are derived values, not raw counts; wrapper macros redefine `pv_kick/pv_wait`, so inclusion order matters.
- Study notes: this is observability-only; useful when correlating behavior in `qspinlock_paravirt.h` with exported lock event counters.
