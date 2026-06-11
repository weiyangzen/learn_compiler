# Research: sources/bpf-next/arch/csky/include/asm/irq_work.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/irq_work.h`
- Purpose: tells generic irq_work that the arch has an interrupt mechanism.
- Key symbols: `arch_irq_work_has_interrupt() -> true`.
- Dependencies/integration: irq_work core.
- Risks: none locally.
- Study notes: trivial capability advertisement.
