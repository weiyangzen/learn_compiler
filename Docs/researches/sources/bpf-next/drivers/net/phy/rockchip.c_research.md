# Research: sources/bpf-next/drivers/net/phy/rockchip.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/rockchip.c`
Purpose: PHY driver for Rockchip integrated Ethernet PHY, mainly adding analog/test-mode initialization and MDI/MDIX handling around genphy.
Important symbols/config: test-mode registers `SMI_ADDR_TST*`, `rockchip_init_tstmode()`, `rockchip_integrated_phy_analog_init()` writes analog amplitude (`WR_ADDR_A7CFG`), `rockchip_integrated_phy_config_init()` disables auto-MDIX by default, `rockchip_set_polarity()` maps ethtool MDI modes, and `rockchip_link_change_notify()` reapplies analog init on 10->100 transitions.
Dependencies/integration: standard phylib callbacks plus `link_change_notify`; registered via a single `phy_driver` entry for `INTERNAL_EPHY_ID`.
Risks/study notes: driver intentionally disables auto-MDIX due board issues, so polarity behavior is opinionated; analog init is retriggered only for `PHY_RUNNING && SPEED_100`; resume ignores `genphy_resume()` return value and always reruns init.
