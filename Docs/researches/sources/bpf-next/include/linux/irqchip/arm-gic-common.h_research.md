# Research: sources/bpf-next/include/linux/irqchip/arm-gic-common.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-gic-common.h`
Purpose: shared ARM GIC definitions used by multiple GIC implementations. Important symbols: default priority `GICD_INT_DEF_PRI` and `gicv2m_init()` declaration for MSI frame setup beneath a parent irqdomain. Dependencies: `arm-vgic-info.h`, fwnode, and irqdomain types. Risks/study notes: intentionally tiny; most behavior is delegated to implementation files and other GIC-specific headers.
