# Research: sources/bpf-next/arch/alpha/kernel/sys_miata.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_miata.c`
- Miata platform code: SRM interrupt decode workaround, Pyxis IRQ setup, complex PCI routing across built-in bridges, and board-specific PCI/init/reboot behavior.
- Important symbols: `miata_srm_device_interrupt`, `miata_init_irq`, `miata_map_irq`, `miata_swizzle`, `miata_init_pci`, `miata_kill_arch`, vector `miata_mv`.
- Dependencies/integration: uses Pyxis/CIA core helpers, `SMC669_Init(0)`, `es1888_init`, common ISA DMA/PIC setup, and optional SRM reset register.
- Risks/study notes: SRM vector handling is explicitly called a “grotty hack” because firmware reports PCI bits offset by 8; USB interrupt on the 82c693 is special-cased by peeking config byte `0x40`; routing behind built-in PCI bridges is encoded directly in the swizzle/map tables.
