# Research: sources/bpf-next/include/linux/of_mdio.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_mdio.h`
- OF helpers for MDIO bus and PHY discovery/registration. It supports registering buses from DT, finding PHY/MDIO devices, fixed-link handling, and connecting netdevs to PHYs.
- Important symbols/config: `of_mdiobus_register()`, `devm_of_mdiobus_register()`, `of_mdio_find_device()`, `of_phy_find_device()`, `of_phy_connect()`, `of_phy_get_and_connect()`, `of_phy_register_fixed_link()`, and `of_mdio_parse_addr()`. Enabled with `CONFIG_OF_MDIO`.
- Dependencies/integration: sits between networking PHY APIs and DT nodes. The inline `of_mdio_parse_addr()` demonstrates canonical `reg` parsing plus error logging.
- Risks/study notes: with `CONFIG_OF_MDIO=n`, registration falls back to non-DT `mdiobus_register()` / `devm_mdiobus_register()`, preserving legacy driver behavior. `of_mdio_parse_addr()` hard-checks PHY address `< PHY_MAX_ADDR`; malformed DT fails probe early.
