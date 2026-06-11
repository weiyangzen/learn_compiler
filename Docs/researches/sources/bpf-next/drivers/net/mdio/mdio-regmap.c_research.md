# Research: sources/bpf-next/drivers/net/mdio/mdio-regmap.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-regmap.c`
Purpose: Helper to expose a regmap-backed MDIO-like device as a one-address clause 22 `mii_bus`.

Important symbols/config: `devm_mdio_regmap_register()`, `mdio_regmap_priv`, and `valid_addr` gate. Optional `autoscan` controls whether only `valid_addr` is probed or all scanning is disabled.

Dependencies/integration: Library-style component for integrated PHY/PCS blocks already accessible through regmap rather than a real MDIO controller.

Risks/study notes: Only clause 22 and only one PHY address are supported. This is useful infrastructure, not a standalone platform driver.
