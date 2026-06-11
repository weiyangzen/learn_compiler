# Research: sources/bpf-next/drivers/net/mdio/mdio-realtek-rtl9300.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-realtek-rtl9300.c`
Purpose: MDIO controller abstraction for RTL9300 switches where software talks to PHYs indirectly through switch ports and SMI bus mappings.

Important symbols/config: Port-to-(bus,addr) mapping arrays, `rtl9300_mdio_phy_to_port()`, clause 22/45 accessors via `SMI_ACCESS_PHY_CTRL_*`, and `rtl9300_mdiobus_init()` which programs polling/interface-selection tables. Bus personality (C22 vs C45) is inferred from child PHY compatibles.

Dependencies/integration: Requires sibling `ethernet-ports` parsing and `phy-handle` traversal to build switch-port mappings. Uses parent syscon regmap and registers one logical `mii_bus` per child MDIO controller node.

Risks: This is configuration-heavy; correctness depends on DT topology and consistent `phy-handle` relationships. Mixed C22/C45 on one SMI bus is explicitly unsupported because mode is selected bus-wide. Study notes: understand port mapping first, then bus creation, then hardware initialization.
