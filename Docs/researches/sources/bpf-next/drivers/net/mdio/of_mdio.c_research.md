# Research: sources/bpf-next/drivers/net/mdio/of_mdio.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/mdio/of_mdio.c`
- Purpose: OF/DT helper layer for MDIO/PHYLIB. It registers MDIO buses from DT nodes, classifies children as PHY vs generic MDIO devices, supports fixed-link bindings, and offers lookup/connect helpers.
- Important symbols: `of_mdiobus_child_is_phy()` implements PHY classification using PHY-ID compatibles, IEEE clause 22/45 compatibles, a whitelist of legacy compatibles, or absence of `compatible`; `__of_mdiobus_parse_phys()` recursively parses children including `ethernet-phy-package`; `__of_mdiobus_register()` registers the bus, applies reset timing properties, populates listed children, and optionally scans addressless PHY nodes; `of_phy_get_and_connect()` and `of_phy_connect()` connect netdevices to PHYs; `of_phy_is_fixed_link()` / `of_phy_register_fixed_link()` support old and new fixed-link DT bindings.
- Dependencies: fwnode-based MDIO helpers (`fwnode_*`), OF property APIs, PHYLIB, fixed PHY support, generic MDIO device creation/registration.
- Integration role: this is the DT-facing translation layer that many MDIO drivers call via `of_mdiobus_register()`, turning firmware descriptions into actual `phy_device` or `mdio_device` instances.
- Risks: fallback PHY scanning for children without `reg` can bind the first responding address and is intentionally noisy; whitelist logic exists only for legacy DT compatibility and warns; recursive package parsing returns `-ENODEV` specially, so error handling needs careful reading.
- Study notes: the key behavior is “mask all PHYs, register bus, then explicitly populate children.” Also note that fixed-link support treats `managed != "auto"` as fixed-like behavior.
