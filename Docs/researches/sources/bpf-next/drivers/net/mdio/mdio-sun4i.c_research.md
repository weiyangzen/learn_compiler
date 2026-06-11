# Research: sources/bpf-next/drivers/net/mdio/mdio-sun4i.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-sun4i.c`
Purpose: Allwinner sun4i EMAC MDIO interface driver using a simple command/data MMIO block and optional PHY regulator.

Important symbols/config: `EMAC_MAC_M*` register set, 100 ms timeout loop around `EMAC_MAC_MIND_REG`, and optional regulator `"phy"` enabled for the bus lifetime.

Dependencies/integration: Standard `mdiobus_alloc_size()` + `of_mdiobus_register()` platform driver with manual cleanup.

Risks: Busy-wait uses `msleep(1)` until timeout, so failures are slow. No clause 45 support. Regulator handling is optional but directly affects probe success when present.
