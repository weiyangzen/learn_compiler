# Research: sources/bpf-next/drivers/net/ethernet/asix/Kconfig

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/Kconfig`
- Purpose: Kconfig surface for non-USB ASIX Ethernet drivers in this subtree.
- Important symbols: `NET_VENDOR_ASIX`, `SPI_AX88796C`, and `SPI_AX88796C_COMPRESSION`.
- Dependencies: `SPI_AX88796C` depends on `SPI` and `GPIOLIB`, and selects `PHYLIB`.
- Integration role: controls whether the AX88796C SPI driver is built, and whether SPI transfer compression is enabled by default at probe time.
- Risks/study notes: compression is described as runtime-tunable, so this config is only the default policy, not a hard capability gate.
