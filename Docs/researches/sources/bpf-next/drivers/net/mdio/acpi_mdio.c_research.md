# Research: sources/bpf-next/drivers/net/mdio/acpi_mdio.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/acpi_mdio.c`
Purpose: ACPI-side helper for registering an `mii_bus` and creating PHY devices from firmware children.

Important symbols/config: `__acpi_mdiobus_register()` masks out autoprobing (`phy_mask = GENMASK(31,0)`), calls `__mdiobus_register()`, binds ACPI companion data to `mdio->dev`, then walks child fwnodes and registers PHYs at `acpi_get_local_address()` results.

Dependencies/integration: Depends on generic fwnode helper `fwnode_mdiobus_register_phy()` and integrates ACPI namespace enumeration with PHYLIB bus registration.

Risks/study notes: Missing/invalid child addresses are silently skipped; absent PHYs log an error only when the helper returns `-ENODEV`. This is glue, not a bus controller.
