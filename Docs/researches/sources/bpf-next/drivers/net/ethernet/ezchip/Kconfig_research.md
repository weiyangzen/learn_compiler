# Research: sources/bpf-next/drivers/net/ethernet/ezchip/Kconfig

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/ezchip/Kconfig`
- Purpose: Kconfig menu for EZchip Ethernet drivers.
- Important configuration: `NET_VENDOR_EZCHIP` is the vendor umbrella; `EZCHIP_NPS_MANAGEMENT_ENET` is the only concrete driver here, tristate, requiring `OF_IRQ` and `HAS_IOMEM`.
- Integration role: exposes the NPS management Ethernet driver as a selectable kernel object.
- Study notes: help text explicitly says the device is simple, interrupt-driven, and has no DMA capability, which matches the FIFO-copy implementation in `nps_enet.c`.
