# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_ethtool.c

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_ethtool.c`
- Purpose: ethtool control plane for stats, channels, ring settings, RSS, flow rules, coalescing, tunables, timestamps, and one private flag.
- Important symbols: string tables for stat naming; `gve_get_ethtool_stats` aggregates per-ring software counters plus NIC-reported stats from `priv->stats_report`; `gve_set_channels`, `gve_set_ringparam`, `gve_set_coalesce`, `gve_set_rxfh`, `gve_set_priv_flags`.
- Dependencies: uses queue/ring reconfiguration helpers from `gve_main.c`, adminq flow/RSS helpers, DQO coalesce helpers from `gve_dqo.h`, and RTNL assertion for stats walking.
- Integration role: operational front-end for dynamic reconfiguration. Several setters trigger full queue reallocation via `gve_adjust_config` / `gve_adjust_queues`, so user-space ethtool directly affects datapath layout.
- Risks: stats layout is order-sensitive across string tables and data filling; NIC stats indexing depends on stopped-queue accounting and report format arithmetic, so off-by-one or stale report contents would mislabel values; DQO exposes descriptor counts differently, so some fields are zeroed by design.
- Study notes: XDP imposes queue symmetry constraints in `set_channels`; `report-stats` private flag starts/stops a timer and zeroes only NIC stats storage, not all driver counters.
