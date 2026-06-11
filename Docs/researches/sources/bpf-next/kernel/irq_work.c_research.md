# Research: sources/bpf-next/kernel/irq_work.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq_work.c`
- Purpose: per-CPU deferred callback framework runnable from hardirq/NMI-safe enqueue paths, with immediate or lazy execution depending on flags and kernel mode.
- Important symbols: per-CPU queues `raised_list`, `lazy_list`, `irq_workd`; claim/enqueue path `irq_work_claim()`, `irq_work_queue()`, `irq_work_queue_on()`; execution path `irq_work_single()`, `irq_work_run_list()`, `irq_work_run()`, `irq_work_tick()`; synchronization `irq_work_sync()`.
- Configuration pivots: `CONFIG_SMP` enables remote enqueue and wakeup irq_work; `CONFIG_PREEMPT_RT` routes non-hard irq_work to per-CPU threads (`irq_work/%u`) and changes wake/sync behavior.
- Dependencies: llist lockless lists, atomic flags in `work->node.a_flags`, scheduler/smpboot thread support, arch hook `arch_irq_work_raise()`, tracepoints, and rcuwait for completion.
- Integration role: generic low-latency deferred-execution substrate used by IRQ and scheduler-adjacent code paths that cannot always run work inline.
- Risks: semantics depend on flag bits (`IRQ_WORK_PENDING`, `IRQ_WORK_CLAIMED`, `IRQ_WORK_BUSY`, `IRQ_WORK_LAZY`, `IRQ_WORK_HARD_IRQ`); remote enqueue on SMP is not NMI-safe; PREEMPT_RT materially changes when callbacks run.
- Study notes: the main mental model is “claim once, enqueue on per-CPU llist, clear pending before callback, clear busy after callback”; the RT split between hard and lazy/threaded work is the main variant.
