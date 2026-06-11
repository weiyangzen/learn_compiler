# Research: sources/bpf-next/include/linux/irqdesc.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqdesc.h`
Purpose: internal interrupt descriptor definition and helpers for the generic IRQ core. Important symbols: `struct irqstat`, `struct irq_redirect`, large `struct irq_desc`, accessor helpers (`irq_data_to_desc()`, `irq_desc_get_*()`), `generic_handle_irq_desc()`, generic-domain handle entry points, and status-query helpers like `irq_is_percpu()`. Dependencies: irq_work, kobject/RCU/mutex, procfs/debugfs/sparse-IRQ/SMP conditionals, and the broader IRQ core. Risks/study notes: `irq_desc` is heavily config-shaped and concurrency-heavy; the comments make clear it combines statistics, locking, affinity, threading, sysfs/procfs, and resend machinery, so any field access outside core helpers is risky.
