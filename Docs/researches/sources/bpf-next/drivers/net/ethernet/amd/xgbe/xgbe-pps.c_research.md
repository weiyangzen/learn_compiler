# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-pps.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-pps.c`
- Purpose: configures hardware PPS/per-out channels on the MAC timestamp block.
- Important symbols: `xgbe_pps_config`, plus small helpers `get_pps_mask`, `get_pps_cmd`, and `get_target_mode_sel`.
- Dependencies/config: uses `MAC_PPSCR` and per-channel target-time/interval/width registers; period conversion divides nanoseconds by `XGBE_V2_TSTAMP_SSINC`.
- Integration role: low-level helper used by the PTP clock `enable` callback in `xgbe-ptp.c` when userspace requests `PTP_CLK_REQ_PEROUT`.
- Risks: refuses configuration if target-time register is busy or computed period is too small (`< 4`). Period conversion is tied to a constant rather than variant-specific runtime state in this file, so correctness depends on that constant matching the active timestamp increment model.
- Study notes: pulse width is hard-coded to 50% duty cycle; disabling a PPS output is done via command field update plus `PPSEN0`.
