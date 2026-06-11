# Research: sources/bpf-next/arch/sparc/include/asm/irq.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/irq.h`
- Purpose: width-dispatch wrapper for SPARC IRQ definitions.
- Key symbols/config: selects `irq_32.h` vs `irq_64.h`.
- Dependencies/integration: shared include point for interrupt code and drivers.
- Risks/study notes: all meaningful content is in the arch-width subheaders.
