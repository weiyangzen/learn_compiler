# Research: sources/bpf-next/arch/alpha/include/asm/hw_irq.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/hw_irq.h`
Purpose: Alpha IRQ-count globals and runtime IRQ-count selection. Key symbols: `irq_err_count`, per-CPU `irq_pmi_count`, `ACTUAL_NR_IRQS`. Depends on `alpha_mv` in generic builds; role is a small hardware-IRQ metadata header. Risks/study: `ACTUAL_NR_IRQS` may differ from compile-time `NR_IRQS`.
