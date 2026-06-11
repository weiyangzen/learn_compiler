# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.c`
- BNGE ethtool implementation covering link reset, pause parameters, a large stats namespace (ring, TPA, port, extended port, per-priority remaps), and standard ETH PHY/MAC/control/pause/RMON statistic exporters.
- Important symbols are `bnge_get_num_stats`, `bnge_get_ethtool_stats`, `bnge_get_strings`, `bnge_get_pauseparam/set_pauseparam`, `bnge_nway_reset`, and `bnge_set_ethtool_ops`. The many `BNGE_*_STATS_*` macros map firmware/HW stats layouts into ethtool string/value arrays.
- Depends on a substantial unseen `struct bnge_net`/ring/statistics model, HWRM link-setting helpers, and capability macros like `BNGE_PHY_CFG_ABLE`, `BNGE_FLAG_PORT_STATS`, `BNGE_GET_RX_PORT_STATS64`, etc. Integration role is the user-facing observability and link-control layer bound to the BNGE netdev.
- Risks/study notes: this file is tightly coupled to external structure layouts and macro-generated offsets not visible here; stats counts and string order must remain perfectly synchronized; per-priority stats rely on `pri2cos_valid` and `pri2cos_idx[]`, so misprogrammed QoS mapping will surface as misleading counters.
