# Research: sources/bpf-next/include/linux/irqflags.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqflags.h`
Purpose: wraps low-level arch interrupt enable/disable/save/restore primitives with tracing, lockdep, and debug checks. Important symbols: lockdep/trace hooks, `raw_local_irq_*` wrappers, traced `local_irq_*` implementations, `irqs_disabled()`, `safe_halt()`, and RAII-style guards `DEFINE_LOCK_GUARD_0(irq, ...)` and `irqsave`. Dependencies/config: arch irqflags/percpu support plus `CONFIG_TRACE_IRQFLAGS`, `CONFIG_PROVE_LOCKING`, `CONFIG_DEBUG_IRQFLAGS`, tracer options, and PREEMPT_RT distinctions. Risks/study notes: ordering between trace and raw operations is the whole point here; code in low-level paths must choose raw vs traced interfaces carefully.
