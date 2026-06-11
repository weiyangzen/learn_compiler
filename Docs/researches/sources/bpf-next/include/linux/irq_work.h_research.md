# Research: sources/bpf-next/include/linux/irq_work.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irq_work.h`
Purpose: public API for deferred irq-work items, including initialization, state inspection, queueing, and synchronization. Important symbols: `__IRQ_WORK_INIT`, `IRQ_WORK_INIT*`, `DEFINE_IRQ_WORK`, `init_irq_work()`, `irq_work_is_pending()/is_busy()/is_hard()`, `irq_work_queue*()`, `irq_work_sync()`, and `irq_work_run()/arch_irq_work_raise()` when `CONFIG_IRQ_WORK` is enabled. Dependencies: `irq_work_types.h`, `rcuwait`, SMP call-single support, and optional arch hooks. Risks/study notes: the state machine comment is the most important visible detail; callers should treat state bits atomically and respect the distinction between lazy and hard-IRQ work.
