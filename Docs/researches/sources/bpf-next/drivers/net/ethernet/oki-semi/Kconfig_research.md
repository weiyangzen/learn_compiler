# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/Kconfig

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/Kconfig`
- Purpose: top-level Kconfig menu gate for OKI Semiconductor Ethernet drivers.
- Important symbols/configuration: defines `NET_VENDOR_OKI` as a vendor visibility switch, default `y`, gated by `PCI`.
- Integration role: conditionally includes `drivers/net/ethernet/oki-semi/pch_gbe/Kconfig`, so all actual driver options are nested beneath this vendor menu.
- Risks: none in code terms; the visible effect is purely configurational.
- Study notes: this is the entry point that makes the `pch_gbe` subtree reachable in kernel config UIs.
