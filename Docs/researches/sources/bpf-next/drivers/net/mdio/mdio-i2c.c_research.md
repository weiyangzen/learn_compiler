# Research: sources/bpf-next/drivers/net/mdio/mdio-i2c.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-i2c.c`
Purpose: Library bridge exposing I2C-attached PHYs as an MDIO bus, including generic I2C/SMBus accessors and a RollBall SFP-specific protocol.

Important symbols/config: Default C22/C45 helpers, SMBus fallback helpers, `mdio_i2c_alloc()`, protocol enum handling (`MDIO_I2C_ROLLBALL`, `MDIO_I2C_MARVELL_C22`), and PHY-address mapping `phy_id + 0x40` with reserved 0x10/0x11 exclusion. RollBall support uses page switching, password unlock, command polling, and an alternate address `0x51`.

Dependencies/integration: Meant for consumers like SFP drivers that have an `i2c_adapter` and want a PHYLIB-visible bus. Uses raw I2C transfer APIs and SFP page/password constants from `<linux/sfp.h>`.

Risks: The RollBall path is stateful and slow, with page save/restore and up to ~200 ms poll loops. Generic helpers return `0xffff` on short/no-response cases, matching MDIO-style absent-PHY semantics rather than propagating exact I2C errors. Study notes: separate generic path, SMBus fallback path, and RollBall special case.
