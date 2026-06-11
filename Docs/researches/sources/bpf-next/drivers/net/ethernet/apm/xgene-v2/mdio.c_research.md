# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mdio.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mdio.c`
- Purpose: implements the v2 MDIO bus, PHY attach, and link-adjust callback.
- Important symbols/config: `xge_mdio_read`, `xge_mdio_write`, `xge_mdio_config`, `xge_mdio_remove`, and `xge_adjust_link`; link modes below full-duplex 1G are pruned after attach.
- Dependencies/integration: uses MAC MII management registers from `mac.h`, phylib for bus/device management, and MAC speed/enable helpers when link changes.
- Risks/study notes: `mdio_bus->phy_mask = 0x1` hardcodes probing assumptions; link adjustment only changes MAC state on speed transitions or full link loss, so debugging should focus on PHY events first.
