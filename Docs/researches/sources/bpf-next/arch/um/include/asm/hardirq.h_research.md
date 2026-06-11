# Research: sources/bpf-next/arch/um/include/asm/hardirq.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/hardirq.h`
- Purpose: hardirq accounting and helpers for UML.
- Important symbols: `irq_cpustat_t`, `irq_stat` percpu declaration, `inc_irq_stat()`, `ack_bad_irq()`.
- Dependencies/integration: tied to Linux IRQ core and optional SMP counters.
- Risks/study notes: only minimal arch-specific behavior is present; most logic is in generic IRQ code.
