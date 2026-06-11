# Research: sources/bpf-next/drivers/net/ethernet/adi/Kconfig

Source group: `group-002381-fa7a03f14b22`
Grouped report: `Docs/researches/groups/group-002381-fa7a03f14b22_research.md`

## `sources/bpf-next/drivers/net/ethernet/adi/Kconfig`
- Purpose: Kconfig entrypoint for Analog Devices Ethernet drivers.
- Important symbols/config: `NET_VENDOR_ADI` gates the submenu and defaults to `y` when `SPI` is enabled. `ADIN1110` is a `tristate` for the ADIN1110 MAC-PHY driver and depends on `SPI && NET_SWITCHDEV`.
- Dependencies/integration: selecting `ADIN1110` also selects `CRC8` and `PHYLIB`, matching the driver’s SPI CRC handling and internal PHY/MDIO integration.
- Risks/study notes: `NET_SWITCHDEV` is mandatory, so the driver is intentionally tied to bridge/switchdev support rather than being a plain SPI netdev. This file is the build-time contract for `adin1110.c`.
