# Research: sources/bpf-next/tools/include/linux/spinlock.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/spinlock.h`
Purpose: pthread-mutex-backed spinlock shim.

Important symbols/configuration: `spinlock_t` and `arch_spinlock_t` both map to `pthread_mutex_t`; lock/unlock/irq/bh variants all collapse to mutex ops; `arch_spin_is_locked()` always returns `true`.

Dependencies/integration: allows reuse of kernel locking APIs in single-process tools.

Risks/study notes: this is behaviorally lossy. `arch_spin_is_locked()` is unusable as a state query, and irq/bh distinctions are erased.
