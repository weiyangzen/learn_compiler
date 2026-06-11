# Research: sources/bpf-next/kernel/locking/qspinlock.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/qspinlock.c`
- Purpose: native queued spinlock slowpath, built around a compact MCS-inspired queue encoded into a 32-bit lock word.
- Important symbols/config: `queued_spin_lock_slowpath()`, per-CPU `qnodes[_Q_MAX_NODES]`, pending-bit path (`_Q_PENDING_VAL`, `_Q_PENDING_LOOPS`), tail encoding via `encode_tail()`, and optional paravirt regeneration under `CONFIG_PARAVIRT_SPINLOCKS`.
- Dependencies: uses helpers/macros from `qspinlock.h`, `qspinlock_stat.h`, `mcs_spinlock.h`, tracepoints, per-CPU node storage, and arch hooks such as `virt_spin_lock()`.
- Integration role: this is the shared slowpath behind queued spinlocks; it first attempts a small pending-bit optimization, then falls back to MCS queuing, and optionally compiles a PV variant by reincluding itself with different macros.
- Risks: nested node-count overflow falls back to direct spinning; correctness depends on packed tail encoding and head/next handoff rules; the self-include PV generation pattern is easy to misread during maintenance.
- Study notes: mentally split the function into three phases: pending-bit optimistic path, MCS queueing, and queue-head lock claim/release.
