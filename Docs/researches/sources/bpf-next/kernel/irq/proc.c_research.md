# Research: sources/bpf-next/kernel/irq/proc.c

Source group: `group-003916-e4b4293ff535`
Grouped report: `Docs/researches/groups/group-003916-e4b4293ff535_research.md`

## `sources/bpf-next/kernel/irq/proc.c`
- Purpose: `/proc/irq/*` management and `/proc/interrupts` rendering.
- Important symbols: proc registration lifecycle `register_irq_proc()`, `unregister_irq_proc()`, `register_handler_proc()`, `unregister_handler_proc()`; affinity readers/writers; `show_interrupts()` main `/proc/interrupts` formatter.
- Configuration pivots: `CONFIG_SMP` enables affinity, hint, effective affinity, and node files; `CONFIG_GENERIC_IRQ_EFFECTIVE_AFF_MASK` adds effective-affinity views; `CONFIG_GENERIC_IRQ_SHOW` enables `show_interrupts()`.
- Dependencies: procfs helpers, seq_file, cpumask parsing/printing, irq descriptor locking, `irq_default_affinity`, per-CPU interrupt stats, and hidden/chained descriptor filters.
- Integration role: user-visible observability and limited control plane for IRQ affinity and interrupt statistics.
- Risks: relies on procfs lifetime guarantees plus separate sparse-IRQ/RCU rules for `/proc/interrupts`; user writes can only target affinity-capable IRQs and reject empty/offline masks; handler subdirectory names must be unique per IRQ.
- Study notes: the access-rules comment at the top is important; it explains why normal proc file handlers can dereference `irq_to_desc()` differently from `/proc/interrupts`.
