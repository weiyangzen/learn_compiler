# Research: sources/bpf-next/include/asm-generic/irqflags.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/irqflags.h`
- Purpose: generic interrupt flag manipulation API skeleton.
- Key symbols: `arch_local_save_flags`, `arch_local_irq_restore`, fallback `arch_local_irq_save/enable/disable`, `arch_irqs_disabled*`, `ARCH_IRQ_DISABLED/ENABLED`.
- Dependencies/integration: core locking/preemption code uses these names; arches must minimally provide save/restore if not overriding all helpers.
- Risks/study notes: the generic model treats flags as a simple enabled/disabled token; richer hardware state requires arch-specific implementations.
