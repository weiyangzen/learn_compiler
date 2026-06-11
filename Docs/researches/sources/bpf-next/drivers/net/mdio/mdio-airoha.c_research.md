# Research: sources/bpf-next/drivers/net/mdio/mdio-airoha.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-airoha.c`
Purpose: Platform MDIO controller driver for Airoha AN7583 with clause 22 and clause 45 support via a syscon-backed regmap.

Important symbols/config: Register field macros around a single base register, polling helper `airoha_mdio_wait_busy()`, and per-read bus reset workaround in `airoha_mdio_reset()`. DT properties used: `reg` and optional `clock-frequency`.

Dependencies/integration: Uses `device_node_to_regmap()` on the parent syscon, reset control, clock rate programming, and `devm_of_mdiobus_register()` for PHY discovery.

Risks: The explicit reset-before-read workaround is essential due to stale readback on unconnected PHYs; removing or reordering it likely breaks absent-PHY behavior. Base address comes from DT `reg` property rather than ioremap resource, so this is tightly coupled to a shared register map design.
