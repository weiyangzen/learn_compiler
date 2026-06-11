# Research: sources/bpf-next/drivers/net/ethernet/ti/netcp_xgbepcsr.c

Source group: `group-002670-2f57ea5d4b16`
Grouped report: `Docs/researches/groups/group-002670-2f57ea5d4b16_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_xgbepcsr.c`
- Purpose: 10G XGBE serdes/PCS-R bring-up code with hardcoded register sequences, PLL lock polling, lane enablement, and limited recovery logic.
- Important symbols: `struct serdes_cfg` plus the large `cfg_*` tables, `netcp_xgbe_serdes_init()`, `netcp_xgbe_serdes_config()`, lane helpers, and the small link-state machine in `netcp_xgbe_check_link_status()`.
- Dependencies/config: depends on `netcp.h` and is called from `netcp_ethss.c` during XGBE probe after MMIO mapping. It also touches XGBE switch registers (`XGBE_CTRL_OFFSET`, `XGBE_SGMII_*_OFFSET`) and serdes registers directly.
- Integration role: this is the hardware-specific serdes bootstrap layer below the generic XGBE NETCP driver; without it, the main driver cannot establish PCS/XGMII link readiness.
- Risks: configuration is almost entirely magic-number programming; comments admit some settings are board-specific (“EVM + RTM-BOC specific”); `PHY_A(serdes)` is hardwired to `0`, so only one TBUS access path is live; `netcp_xgbe_serdes_check_lane()` return value is ignored by `netcp_xgbe_serdes_config()`, so lane-training failure does not propagate.
- Study notes: read this as a sequencer, not a reusable abstraction. The useful map is reset -> CMU config -> lane config -> common enable -> PLL enable -> lock wait -> XGMII enable -> lane check.
