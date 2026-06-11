# Research: sources/bpf-next/drivers/net/mdio/fwnode_mdio.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/fwnode_mdio.c`
Purpose: Generic firmware-node helper layer for PHY registration, including optional PSE control and MII timestamper discovery.

Important symbols/config: `fwnode_mdiobus_register_phy()`, `fwnode_mdiobus_phy_device_register()`, `fwnode_find_pse_control()`, and `fwnode_find_mii_timestamper()`. Handles both ACPI and OF nodes, `broken-turn-around`, IRQ acquisition, and node ownership transfer to `phy->mdio.dev`.

Dependencies/integration: Sits between firmware description and PHYLIB core (`get_phy_device`, `phy_device_create`, `phy_device_register`, `phy_device_remove`). Also touches optional `CONFIG_PSE_CONTROLLER` and mii timestamper registration.

Risks: Mixed ownership/error paths are easy to miss: timestamper unregister, fwnode refcounts, and PHY removal/free all need to stay paired. ACPI and OF flows diverge materially. Study notes: follow the `is_acpi_node` / `is_of_node` split and the later attachment of `phy->psec` and `phy->mii_ts`.
