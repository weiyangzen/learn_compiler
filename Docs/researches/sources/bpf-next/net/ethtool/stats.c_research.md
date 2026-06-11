# Research: sources/bpf-next/net/ethtool/stats.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/stats.c`
- Purpose: serves standardized ethtool statistics groups over netlink and provides helper aggregators for EMAC/PMAC split MAC-layer stats.
- Important symbols: `stats_parse_request()`, `stats_prepare_data()`, `stats_fill_reply()`, name tables such as `stats_std_names`, `stats_eth_mac_names`, and aggregation helpers like `ethtool_aggregate_mac_stats()`.
- Dependencies/integration: uses bitset parsing helpers, PHY helpers (`phy_ethtool_get_phy_stats()`), optional driver callbacks (`get_eth_phy_stats`, `get_eth_mac_stats`, `get_eth_ctrl_stats`, `get_rmon_stats`), and RMON histogram metadata via `struct ethtool_rmon_hist_range`.
- Risks/study notes: all stats structures are prefilled with `0xff` (`ETHTOOL_STAT_NOT_SET`) so unset counters are silently omitted from replies. Aggregate-source validation rejects PMAC/EMAC requests unless MAC Merge is supported. Histogram output depends on both value array and `rmon_ranges` being present and internally consistent.
