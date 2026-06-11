# Research: sources/bpf-next/include/asm-generic/irq_work.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/irq_work.h`
- Purpose: default indication that IRQ-work does not have a dedicated interrupt mechanism.
- Key symbols: `arch_irq_work_has_interrupt() -> false`.
- Dependencies/integration: used by irq_work subsystem to choose polling/self-IPI behavior.
- Risks/study notes: arches with real irq-work interrupts must override.
