# Research: sources/bpf-next/arch/alpha/kernel/sys_alcor.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_alcor.c`
- Machine-vector implementation for Alcor/XLT systems: IRQ controller, PCI IRQ routing, PCI init quirks, and reboot handling.
- Important symbols: `alcor_irq_type`, `alcor_device_interrupt`, `alcor_init_irq`, `alcor_map_irq`, `alcor_init_pci`, vectors `alcor_mv` and `xlt_mv`; uses GRU registers for mask/clear.
- Dependencies/integration: plugs into `alpha_mv` selection from `setup.c`; builds on CIA core helpers, ISA PIC/DMA init, common PCI swizzling, and optional SRM interrupt path override.
- Risks/study notes: PCI routing tables are hardcoded by IDSEL/pin; Alcor and XLT share most behavior, with XLT detection inferred from onboard TULIP presence; ISA interrupts require explicit GRU dismiss in addition to i8259 ack.
