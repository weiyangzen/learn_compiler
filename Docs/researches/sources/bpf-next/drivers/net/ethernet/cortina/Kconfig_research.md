# Research: sources/bpf-next/drivers/net/ethernet/cortina/Kconfig

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cortina/Kconfig`
Purpose: Kconfig entry for Cortina Gemini Ethernet support.
Important symbols/configuration: `NET_VENDOR_CORTINA` vendor gate and `GEMINI_ETHERNET` tristate depending on `OF` and `HAS_IOMEM`, selecting `PHYLIB` and `CRC32`.
Dependencies/integration: controls whether `gemini.o` builds and whether DT/platform-based Gemini support is offered.
Risks: no explicit dependency on `NETDEVICES` is shown here because it is expected from higher menu context.
Study notes: the driver is positioned as OF/platform-specific and PHYLIB-based.
