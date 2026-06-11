# Research: sources/bpf-next/arch/arm/kernel/bios32.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/bios32.c`
Purpose: ARM PCI BIOS-style support layer and fixup collection. Important symbols/config: status reporting helpers, many `DECLARE_PCI_FIXUP_HEADER()` device quirks, bus feature negotiation in `pcibios_fixup_bus()`, swizzle/map IRQ helpers, bridge/resource initialization, `pci_common_init_dev()`, and resource alignment logic. Dependencies/integration: depends on generic PCI core plus ARM `hw_pci`/`pci_sys_data` platform hooks. Risks/study: mixes generic ARM PCI glue with board-era device quirks; resource window setup and fixups are the main integration hotspots.
