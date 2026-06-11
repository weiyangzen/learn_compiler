# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.c`
- Purpose: MDIO bus access, PHY/fixed-PHY hookup, pause autoneg flow control, and MAC/PHY link synchronization for `hibmcge`.
- Important symbols: Clause 22 accessors `hbg_mdio_read22()`/`write22()`, command path `hbg_mdio_cmd_send()`, fixed-PHY fallback for `HBG_NO_PHY`, `hbg_phy_adjust_link()` translating PHY speed to hardware port modes, and `hbg_fix_np_link_fail()` retry logic.
- Dependencies/integration: uses `hbg_hw_adjust_link()`, pause programming, Linux PHY/fixed PHY/MDIO APIs, and register definitions from `hbg_reg.h`; started/stopped from netdev open/stop.
- Risks/study notes: NP-link repair intentionally restarts PHY instead of `phy_reset()`; only one PHY address is unmasked on the bus; `hbg_push_link_status()` in diagnose assumes `priv->mac.phydev` exists, so fixed-PHY path still matters.
