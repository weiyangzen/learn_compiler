# Research: sources/bpf-next/drivers/ssb/driver_mipscore.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_mipscore.c`
- Purpose: Broadcom MIPS core support for IRQ routing, serial-port discovery, flash detection, and CPU clock derivation.
- Important symbols: `ssb_mips_irq`, `set_irq`, `ssb_cpu_clock`, `ssb_mipscore_init`, `ssb_mips_flash_detect`, and global flash platform-device descriptors `ssb_pflash_dev`/`ssb_pflash_resource`.
- Dependencies/integration: depends on ChipCommon or EXTIF for timing, serial, and flash details; uses `ssb_calc_clock_rate`, PMU clock helpers, and BCM47xx NVRAM initialization when present.
- Hardware behavior: maps SSB backplane IRQ flags onto MIPS IRQ lines 2-6, preferring dedicated lines for PCI/Ethernet/WLAN/USB cores. Flash detection distinguishes serial vs parallel flash based on ChipCommon capabilities.
- Risks: IRQ reassignment recursively evicts existing owners (`set_irq(olddev, 0)`), so understanding final routing requires tracing the full bus scan order. Global flash platform-device instances again imply shared singleton registration style.
- Study notes: this file is the embedded-policy layer for SSB buses: it decides practical IRQ allocation, serial exposure, and flash topology after lower-level core discovery.
