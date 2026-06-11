# Research: sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/irq.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cavium-octeon/irq.h`
Purpose: Octeon IRQ-numbering map. `enum octeon_irq` defines CPU, CIU, watchdog, mailbox, PCI, TWSI, and timer IRQ ranges, with MSI expansion under `CONFIG_PCI_MSI`; integration role is the canonical IRQ namespace for Octeon interrupt controllers. Risks/study: numbering is sparse and partly computed by offsets, so consumers must not assume dense contiguous device IRQ blocks.
