# Research: sources/bpf-next/arch/arm/mach-versatile/versatile.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/versatile.c`
- Purpose: DT machine support for Versatile boards, including MMCI status callbacks, static system-controller mapping, timer-clock setup, PCI-backplane detection, and OF population.
- Important symbols: `mmc_status()`, `mmc0_plat_data`/`mmc1_plat_data`, `versatile_auxdata_lookup`, `versatile_map_io()`, `versatile_init_early()`, `versatile_dt_pci_init()`, and `DT_MACHINE_START(VERSATILE_PB, ...)`.
- Dependencies/integration: relies on system-controller MMIO, DT node mutation via `of_update_property()` to disable absent PCI, and generic OF population.
- Risks/study notes: PCI detection mutates the live device tree property set; system-controller mapping is assumed for both timer setup and MMC status.
