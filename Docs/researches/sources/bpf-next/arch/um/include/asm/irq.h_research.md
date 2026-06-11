# Research: sources/bpf-next/arch/um/include/asm/irq.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/irq.h`
- Purpose: UML IRQ numbering/layout.
- Important symbols: fixed signal-based IRQ numbers, vector-network IRQ range, `UM_FIRST_DYN_IRQ`, `NR_IRQS`.
- Dependencies/integration: used by IRQ registration paths and driver code.
- Risks/study notes: dynamic IRQ space changes when `CONFIG_UML_NET_VECTOR` and/or `CONFIG_PCI_MSI` are enabled.
