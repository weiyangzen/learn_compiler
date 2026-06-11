# Research: sources/bpf-next/include/asm-generic/hardirq.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/hardirq.h`
- Purpose: generic per-CPU hardirq accounting layout and bad-IRQ acknowledgment fallback.
- Key symbols/config: `irq_cpustat_t`, `DECLARE_PER_CPU_ALIGNED(irq_stat)`, optional `__nmi_count` under `ARCH_WANTS_NMI_IRQSTAT`, `ack_bad_irq()`.
- Dependencies/integration: used by interrupt entry/exit accounting and generic IRQ code.
- Risks/study notes: fallback `ack_bad_irq()` only logs; real hardware controllers often need arch-specific handling.
