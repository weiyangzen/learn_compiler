# Research: sources/bpf-next/drivers/net/ethernet/dec/Kconfig

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/Kconfig`
- Purpose: vendor-level Kconfig menu for DEC Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_DEC` boolean gate, default `y`, depends on `PCI || EISA || CARDBUS`, and sources only `drivers/net/ethernet/dec/tulip/Kconfig`.
- Dependencies/integration: acts purely as configuration plumbing above the Tulip-family submenu.
- Risks: no direct code risk; build visibility of DEC drivers is entirely hidden if this vendor gate is disabled.
- Study notes: useful for tracing how Tulip and related drivers become selectable in kernel config.
