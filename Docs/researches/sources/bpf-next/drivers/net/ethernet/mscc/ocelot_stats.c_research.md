# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_stats.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_stats.c`
- Purpose: counter infrastructure for Ocelot ports, including hardware stat layout description, periodic polling, wrap handling, ethtool string/export helpers, and aggregation into rtnl/ethtool/MM/PTP statistics.
- Important symbols/config: `enum ocelot_stat`, layout tables `ocelot_stats_layout` and `ocelot_mm_stats_layout`, contiguous-region batching via `struct ocelot_stats_region`, delayed polling work `stats_work`, and dual locks `stat_view_lock`/`stats_lock`.
- Dependencies/integration: uses SYS counter registers, optional `ocelot->ops->update_stats`, per-port `ts_stats` for PTP telemetry, and many ethtool stat families (`pause`, `rmon`, `mac`, `phy`, `mm`, `ts`).
- Behavior: hardware counters are bulk-read per port into temporary region buffers, then folded into 64-bit software counters with 32-bit wrap detection; targeted getters can force a fresh per-port update before populating ethtool structures.
- Risks/study notes: efficient bulking depends on `enum ocelot_stat` staying in the same order as hardware register addresses, and the code emits a WARN if that invariant breaks; `ocelot_port_get_stats64()` reads cached counters only, so rtnl stats can lag until the periodic worker or an explicit stats getter refreshes them.
