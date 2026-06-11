# Research: sources/bpf-next/arch/csky/include/asm/irqflags.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/irqflags.h`
- Purpose: local interrupt enable/disable/save/restore helpers.
- Key symbols: `arch_local_irq_save/enable/disable/restore`, `arch_local_save_flags`, `arch_irqs_disabled_flags`.
- Dependencies/integration: uses `mfcr/mtcr("psr")`; includes generic irqflags helpers.
- Risks: direct PSR writes must preserve unrelated status bits correctly.
- Study notes: IRQ disabled test uses bit 6 convention from PSR layout.
