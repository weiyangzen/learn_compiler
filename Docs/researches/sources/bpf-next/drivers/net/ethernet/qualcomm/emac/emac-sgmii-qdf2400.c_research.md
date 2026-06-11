# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii-qdf2400.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii-qdf2400.c`
Purpose: QDF2400-specific SGMII v2 lane and PCS initialization. Key pieces are the per-lane digital register programming table `sgmii_laned`, PCS table `physical_coding_sublayer_programming`, and `emac_sgmii_init_qdf2400()` which resets PCS, starts the lane state machine with `SGMII_LN_RSM_START`, waits for `SGMII_PHY_LN_LANE_STATUS` bit 1, then disables loopback and masks interrupts. Depends on shared v2 register definitions from `emac.h` plus `phy->base` and `phy->digital` mappings from `emac_sgmii_config()`. Risks/study notes: success assumes the second MMIO resource exists and that the undocumented “bit 1 == c_ready” convention is stable; no fallback if lane digital programming partially succeeds.
