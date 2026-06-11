# Research: sources/bpf-next/arch/sparc/include/asm/irq_32.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/irq_32.h`
- Purpose: minimal 32-bit SPARC IRQ namespace and SBI init declaration.
- Key symbols/config: `NR_IRQS 64`, `irq_canonicalize(irq)`, `sun4d_init_sbi_irq()`, and `NO_IRQ`.
- Dependencies/integration: used by 32-bit interrupt subsystem and legacy sun4d setup.
- Risks/study notes: very small IRQ space compared with sparc64; any code assuming large logical IRQ ranges is wrong on this side.
