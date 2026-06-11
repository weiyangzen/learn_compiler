# Research: sources/bpf-next/drivers/net/ethernet/microchip/Kconfig

Source group: `group-002588-0901da3d2caf`
Grouped report: `Docs/researches/groups/group-002588-0901da3d2caf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/Kconfig`
- **Purpose:** Vendor menu for Microchip Ethernet drivers under `drivers/net/ethernet`.
- **Important symbols/configuration:** `NET_VENDOR_MICROCHIP` gates the submenu. Visible driver configs are `ENC28J60`, `ENC28J60_WRITEVERIFY`, `ENCX24J600`, and `LAN743X`. `LAN743X` selects `FIXED_PHY`, `CRC16`, `CRC32`, and `PHYLINK`; `ENC28J60` selects `CRC32`.
- **Dependencies:** `ENC28J60` and `ENCX24J600` depend on `SPI`; `LAN743X` depends on `PCI` and `PTP_1588_CLOCK_OPTIONAL`. Additional families are pulled in through subordinate `source` statements for `lan865x`, `lan966x`, `sparx5`, `vcap`, and `fdma`.
- **Integration role:** This file is the user-facing build entry point that decides which Microchip drivers and subdirectories become eligible for compilation.
- **Risks and study notes:** `NET_VENDOR_MICROCHIP` is only a menu gate, not a hard build dependency. `ENC28J60_WRITEVERIFY` is explicitly a debug/verification option that changes runtime behavior in the driver. The file is useful for mapping feature names to modules before reading the corresponding `Makefile` and implementation sources.
