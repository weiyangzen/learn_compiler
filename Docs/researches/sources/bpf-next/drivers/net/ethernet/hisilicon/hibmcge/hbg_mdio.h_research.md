# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.h`
- Purpose: MDIO/PHY control declarations.
- Important symbols/config: exports `hbg_mdio_init()`, `hbg_phy_start()`, `hbg_phy_stop()`, and `hbg_fix_np_link_fail()`.
- Dependencies/integration: included by main and service/reset flows.
- Risks/study notes: explicitly separates PHY lifecycle and error repair from core hardware init.
