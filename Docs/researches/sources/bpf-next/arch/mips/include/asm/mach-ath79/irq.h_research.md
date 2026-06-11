# Research: sources/bpf-next/arch/mips/include/asm/mach-ath79/irq.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/irq.h`
ATH79 IRQ numbering layout. It defines CPU, misc, PCI, IP2, and IP3 IRQ bases/counts, total `NR_IRQS`, and convenience macros for mapping offsets into global IRQ numbers before including `mach-generic/irq.h`. Integration role is namespace partitioning across interrupt controllers. Study note: this file is pure numbering policy, but it is foundational for driver IRQ references.
