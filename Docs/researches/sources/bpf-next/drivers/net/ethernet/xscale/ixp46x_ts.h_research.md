# Research: sources/bpf-next/drivers/net/ethernet/xscale/ixp46x_ts.h

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xscale/ixp46x_ts.h`
- Purpose/integration: register/bitfield ABI for the IXP46x time-sync/PTP block, shared by the Ethernet driver and the PTP clock driver.
- Important symbols/config: register maps `struct ixp46x_ts_regs` and `struct ixp46x_channel_ctl`, timing constants `DEFAULT_ADDEND` and `TICKS_NS_SHIFT`, event/control bits (`TSCR_*`, `TSER_*`, `TX_SNAPSHOT_LOCKED`, `RX_SNAPSHOT_LOCKED`), and `ixp46x_ptp_find()`.
- Study notes/risks: the inline stub under `!CONFIG_PTP_1588_CLOCK_IXP46X` cleanly degrades callers to `-ENODEV`; this header is the key binary contract for MMIO field layout and timestamp scaling.
