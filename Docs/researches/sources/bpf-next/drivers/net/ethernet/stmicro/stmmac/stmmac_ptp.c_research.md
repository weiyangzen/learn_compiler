# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ptp.c`
- Purpose: PTP hardware clock control, adjustment, registration, and feature enablement for stmmac MACs.
- Important symbols: `stmmac_adjust_freq()`, `stmmac_adjust_time()`, `stmmac_get_time()`, `stmmac_set_time()`, `stmmac_enable()`, `stmmac_ptp_register()`, `stmmac_ptp_unregister()`, and exported clock-op templates `stmmac_ptp_clock_ops` / `dwmac1000_ptp_clock_ops`.
- Feature handling: supports addend-based frequency adjust, direct time set/get, flexible PPS/perout, external timestamp capture, and optional cross-timestamping through `plat->crosststamp`.
- Dependencies: PTP kernel framework, hardware helpers such as `stmmac_config_addend()`, `stmmac_adjust_systime()`, `stmmac_flex_pps_config()`, EST/TAS helpers, and lock/mutex primitives for safe concurrent register access.
- Integration role: hooks into the main driver through `priv->ptp_clock_ops`, `priv->ptpaddr`, DMA capability discovery (`pps_out_num`, `aux_snapshot_n`), and optional EST rescheduling when time is adjusted.
- Risks: `stmmac_adjust_time()` temporarily disables EST, recomputes basetime, and re-enables it; failures there leave timing features partly degraded. Perout start-time handling treats “past” times as offsets plus a safety margin, which is pragmatic but subtle.
- Study notes: GMAC4 CDC error adjustment is derived from PTP clock rate; auxiliary snapshot enable logic only permits one active channel at a time via `PTP_ACR_MASK`.
