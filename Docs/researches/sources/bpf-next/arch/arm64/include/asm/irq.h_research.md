# Research: sources/bpf-next/arch/arm64/include/asm/irq.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/irq.h`
Purpose: arm64 IRQ hook declarations. Key symbols: `arch_trigger_cpumask_backtrace()`, `set_handle_irq()`, `set_handle_fiq()`, `nr_legacy_irqs()`. Depends on generic IRQ infrastructure; integrates with low-level IRQ dispatch registration and SMP backtrace triggering. Risks/study: no legacy IRQs are advertised.
