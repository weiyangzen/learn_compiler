# Research: sources/bpf-next/drivers/net/ethernet/davicom/Kconfig

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/davicom/Kconfig`
Purpose: Kconfig entries for Davicom Ethernet drivers in this subtree.
Important symbols/configuration: vendor gate `NET_VENDOR_DAVICOM`; `DM9000` tristate with architecture constraints and `CRC32`/`MII`; optional `DM9000_FORCE_SIMPLE_PHY_POLL`; `DM9051` tristate depending on SPI and selecting `CRC32`, `MDIO`, `PHYLIB`, `REGMAP_SPI`.
Dependencies/integration: governs build exposure of `dm9000` and `dm9051`.
Risks: `DM9000_FORCE_SIMPLE_PHY_POLL` explicitly warns it is invalid with external PHYs.
Study notes: only configuration/build metadata is present here; no driver implementation is included in the prompt.
