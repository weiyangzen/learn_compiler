# Research: sources/bpf-next/arch/alpha/kernel/sys_mikasa.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_mikasa.c`
- Mikasa-Primo machine support: simple external interrupt-mask register management and PCI slot-to-IRQ routing.
- Important symbols: `mikasa_irq_type`, `mikasa_device_interrupt`, `mikasa_init_irq`, `mikasa_map_irq`, vector `mikasa_primo_mv`; hardware mask register at port `0x536`.
- Dependencies/integration: plugs into CIA init, i8259/ISA DMA helpers, and optionally swaps to `srm_device_interrupt` when running under SRM.
- Risks/study notes: device interrupt code synthesizes a combined pending bitmap from custom summary ports plus PIC state; routing tables include non-device conditions like power-supply fail and temperature warning, but only PCI/SCSI lines are mapped into Linux IRQs here.
