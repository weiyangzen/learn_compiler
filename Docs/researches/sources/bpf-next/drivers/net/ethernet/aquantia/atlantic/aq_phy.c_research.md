# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_phy.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_phy.c`
- Purpose: low-level MDIO/PHY access utilities plus PHY presence detection and the PHY-side PTP-disable workaround.
- Important symbols/config: `aq_mdio_busy_wait`, `aq_mdio_read_word`, `aq_mdio_write_word`, semaphore-protected `aq_phy_read_reg`/`aq_phy_write_reg`, `aq_phy_init_phy_id`, `aq_phy_init`, `aq_phy_disable_ptp`.
- Dependencies/integration: uses Atlantic low-level MDIO register helpers from `hw_atl_llh*`; called from NIC init, PTP/extts code, and B0 hardware helpers that read PHY-backed timestamp/GPIO state.
- Risks/study notes: MDIO paths use polling timeouts and a firmware semaphore; failures collapse to sentinel values like `0xffff`/`0xffffffff`; `aq_phy_disable_ptp` clears `HW_ATL_PTP_DISABLE_MSK`, so the naming suggests a hardware-defined polarity worth verifying against register docs.
