# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-ptp.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-ptp.c`
- Purpose: registers and implements the Linux PTP clock interface on top of the hardware timestamp block.
- Important symbols: PTP callbacks `xgbe_adjfine`, `xgbe_adjtime`, `xgbe_gettimex`, `xgbe_settime`, `xgbe_enable`, plus `xgbe_ptp_register` and `xgbe_ptp_unregister`.
- Dependencies/config: depends on timestamp register helpers from `xgbe-hwtstamp.c`, `pdata->tstamp_lock`, PPS support (`pdata->pps`), and hardware feature counts (`pps_out_num`, `aux_snap_num`).
- Integration role: exposes the NIC’s hardware clock to the kernel/userland PTP stack, while delegating raw register operations to the timestamp helper layer.
- Risks: `max_adj` is set to `pdata->ptpclk_rate`; whether that is the ideal bound depends on hardware semantics not shown here. `xgbe_enable` assumes `request->perout.index` is valid for `pdata->pps`.
- Study notes: registration zeroes `MAC_TSCR` and defaults hwtstamp config to off/none; `gettimex64` brackets hardware reads with system timestamps for cross-timestamping support.
