# Research: sources/bpf-next/include/linux/interrupt.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/interrupt.h`
- Purpose: central IRQ/softirq/tasklet public header. It defines interrupt trigger/behavior flags, `struct irqaction`, affinity descriptors, softirq IDs, tasklet APIs, probing helpers, and thin wrappers around core IRQ allocation/enabling interfaces.
- Important symbols/config: `IRQF_*` flag space controls sharing, threading, suspend behavior, percpu delivery, and timer semantics; `request_irq()`/`devm_request_irq()` force `IRQF_COND_ONESHOT`; `struct irq_affinity{,_desc,_notify}` model SMP affinity policy; `force_irqthreads()` is config/static-key driven; `NR_SOFTIRQS`, `softirq_action`, tasklet state bits, and `SOFTIRQ_HOTPLUG_SAFE_MASK` expose deferred-execution plumbing.
- Dependencies/integration/risks/study notes: pulls in IRQ core, cpumask, workqueue, jump-label, arch IRQ/ptrace headers and exposes many extern hooks implemented elsewhere. Heavy `#ifdef CONFIG_SMP`, `CONFIG_PREEMPT_RT`, `CONFIG_LOCKDEP`, `CONFIG_IRQ_FORCED_THREADING`, `CONFIG_PROC_FS`, `CONFIG_GENERIC_IRQ_PROBE` gating means semantics vary materially by build. Study the inline helpers that silently degrade to `-EINVAL`/no-op on !SMP or !feature builds, and the deprecated tasklet API comments.
