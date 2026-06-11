# Research: sources/bpf-next/drivers/net/ethernet/amazon/Kconfig

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/Kconfig`
- Purpose: Kconfig entry point for Amazon Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_AMAZON` gates vendor submenu visibility; `ENA_ETHERNET` is the real build option, `tristate`, dependent on `PCI_MSI`, little-endian CPUs, and optional PTP clock support, while selecting `DIMLIB` and `NET_DEVLINK`.
- Dependencies: kernel Kconfig symbols for MSI, endianness, PTP, devlink, and dynamic interrupt moderation library.
- Integration role: controls whether `drivers/net/ethernet/amazon/ena/` is compiled.
- Risks: `ENA_ETHERNET` is unavailable on big-endian builds by design; PTP support is optional at dependency level, so runtime PHC paths must still handle absence cleanly.
- Study notes: the `select NET_DEVLINK` line explains why devlink support is wired into ENA sources.
