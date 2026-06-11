# Research: sources/bpf-next/drivers/net/ethernet/synopsys/Kconfig

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/Kconfig`
Build-time configuration entry for Synopsys Ethernet support, defining `NET_VENDOR_SYNOPSYS`, `DWC_XLGMAC`, and optional `DWC_XLGMAC_PCI`, with `BITREVERSE` and `CRC32` selected for the XLGMAC core. In this subset the only visible bus front-end is PCI, so enabling `DWC_XLGMAC` without PCI is only sensible if other glue exists elsewhere.
