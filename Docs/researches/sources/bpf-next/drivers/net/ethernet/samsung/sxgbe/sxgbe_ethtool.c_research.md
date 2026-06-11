# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_ethtool.c

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_ethtool.c`
- Purpose: ethtool support for SXGBE, including stats, coalescing, RSS hash field configuration, register dumps, channel reporting, EEE control, and message level.
- Important symbols: `sxgbe_gstrings_stats[]` maps `sxgbe_extra_stats` into ethtool counters; `sxgbe_get/set_eee()`, `sxgbe_get/set_coalesce()`, `sxgbe_get/set_rxfh_fields()`, `sxgbe_get_regs()`, and `sxgbe_set_ethtool_ops()`.
- Dependencies: `sxgbe_common.h`, `sxgbe_reg.h`, `sxgbe_dma.h`, PHY and PTP helpers, and the clock framework for RIWT/usec conversion.
- Integration role: exposes driver/runtime capabilities to userspace diagnostics and tuning. It consumes fields from `sxgbe_priv_data` and issues hardware operations through the stored ops tables.
- Risks: coalescing conversion depends on `clk_get_rate(priv->sxgbe_clk)` and silently returns 0 if clock rate is unavailable; `set_rxfh_fields()` ORs new RSS mode bits into the existing control register, so changing flow types may accumulate stale enables rather than replace them.
- Study notes: the stats table is a direct reflection of `sxgbe_extra_stats`; this file is a good map of which internal counters the rest of the driver is expected to maintain.
