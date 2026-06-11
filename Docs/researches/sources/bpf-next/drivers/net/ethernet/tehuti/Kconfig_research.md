# Research: sources/bpf-next/drivers/net/ethernet/tehuti/Kconfig

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/Kconfig`
- Purpose: Kconfig menu for Tehuti PCI Ethernet drivers.
- Important symbols: `NET_VENDOR_TEHUTI` gates the submenu; `TEHUTI` enables the legacy `tehuti` 10G driver; `TEHUTI_TN40` enables the newer TN40xx driver.
- Dependencies/integration: `TEHUTI_TN40` selects `PAGE_POOL`, `FW_LOADER`, and `PHYLINK`, which matches the newer implementation style in `tn40.c`; both drivers depend on PCI.
- Risks: both legacy and TN40xx drivers can be enabled independently, so research/build work needs to track which code path a platform actually uses.
- Study notes: this file is the quickest way to separate the old monolithic `tehuti.c` driver from the newer split `tn40*.c` implementation.
