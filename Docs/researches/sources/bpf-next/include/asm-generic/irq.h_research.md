# Research: sources/bpf-next/include/asm-generic/irq.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/irq.h`
- Purpose: generic IRQ-count upper bound and trivial canonicalization.
- Key symbols: default `NR_IRQS 64`, `irq_canonicalize(irq)`.
- Dependencies/integration: used by irq-core sizing and generic code expecting an arch header.
- Risks/study notes: `NR_IRQS` is only a static upper bound; too small breaks mappings, too large wastes memory.
