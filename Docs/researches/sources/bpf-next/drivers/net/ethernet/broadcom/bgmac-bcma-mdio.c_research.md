# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-bcma-mdio.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-bcma-mdio.c`
- BCMA-specific MDIO transport for BGMAC: raw PHY read/write, legacy chip-specific PHY init sequences, `mii_bus` registration, and reset glue.
- Important symbols are `bcma_mdio_phy_read/write`, `bcma_mdio_phy_init`, `bcma_mdio_phy_reset`, and `bcma_mdio_mii_register/unregister`. The `BUILD_BUG_ON` checks pin BGMAC register definitions to BCMA common-core definitions for BCM4706.
- Depends on BCMA core accessors, phylib/mdiobus/of_mdio, and `struct bgmac` from `bgmac.h`. It integrates under `bgmac-bcma.c`, which creates the bus and later uses phylib on top of it.
- Risks/study notes: legacy PHY init is hard-coded by chip/package rather than PHY ID; timeout handling returns `0xffff` or `-ETIMEDOUT`, so callers must treat failures carefully; write path pokes MDIO interrupt status in a somewhat ad hoc way.
