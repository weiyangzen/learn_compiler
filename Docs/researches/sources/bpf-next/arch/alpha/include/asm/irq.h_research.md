# Research: sources/bpf-next/arch/alpha/include/asm/irq.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/irq.h`
Purpose: compile-time `NR_IRQS` selection across Alpha platforms and minor IRQ helpers. Key symbols: many `CONFIG_ALPHA_*` cases, `irq_canonicalize()`, `perf_irq`. Depends on Kconfig selection; role is sizing static IRQ tables and normalizing ISA IRQ 2 to 9. Risks/study: generic-kernel `NR_IRQS` is intentionally only an upper bound.
