# Research: sources/bpf-next/drivers/net/mdio/mdio-bcm-unimac.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-bcm-unimac.c`
Purpose: Broadcom UniMAC MDIO controller with configurable wait function, optional clock tuning, and a PHY-first-transaction workaround.

Important symbols/config: `unimac_mdio_read/write`, `unimac_mdio_poll`, `unimac_mdio_reset`, and `unimac_mdio_clk_set`. Platform data can override bus name, wait function, PHY mask, and clock; DT can request `clock-frequency`.

Dependencies/integration: Often embedded inside MAC register space, hence plain `devm_ioremap()` instead of resource helpers. Registers via `of_mdiobus_register()`, supports PM resume by restoring divider.

Risks: The reset hook’s dummy BMSR reads are a hardware quirk workaround for integrated BCM7xxx PHYs; skipping it can make PHY enumeration fail. Endianness handling is architecture-conditional and easy to overlook.
