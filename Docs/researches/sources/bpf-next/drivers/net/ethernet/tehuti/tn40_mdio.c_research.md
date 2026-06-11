# Research: sources/bpf-next/drivers/net/ethernet/tehuti/tn40_mdio.c

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40_mdio.c`
- Purpose: Clause 45 MDIO access layer plus synthetic software-node registration for boards that need an AQR105 PHY description.
- Important symbols: low-level accessors `tn40_mdio_read`, `tn40_mdio_write`, polling helper `tn40_mdio_wait_nobusy`, bus callbacks `tn40_mdio_read_c45`/`write_c45`, node registration `tn40_swnodes_register`, public init/cleanup `tn40_mdiobus_init`, `tn40_swnodes_cleanup`.
- Dependencies/integration: uses `mii_bus`, phylink-facing MDIO registration, `software_node`/`property_entry`, and TN40 MDIO register bits from `tn40_regs.h`; it populates `priv->mdio` for later PHY discovery in `tn40_phy.c`.
- Risks: AQR105 handling is hardcoded to PHY address 1 and a fixed compatible string plus firmware filename; cleanup paths are device-ID-specific, so partial-init failures need careful auditing.
- Study notes: this file shows how the TN40 driver bridges missing firmware/DT description by synthesizing nodes in software, which is a key integration detail for TN9510-class boards.
