# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ethtool.c

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ethtool.c`
Purpose: shared `ethtool` implementation for Wangxun devices. It exposes statistics, link/WoL/pause/ring/coalesce/channel/RSS/timestamp operations, plus a reduced VF-only `ethtool_ops`.

Important symbols/configuration:
- `struct wx_stats`, `WX_STAT`, and the `wx_gstrings_*` tables define how driver fields in `struct wx` are exported as ethtool stats.
- `wx_get_sset_count`, `wx_get_strings`, `wx_get_ethtool_stats` build the stats ABI dynamically based on `WX_FLAG_FDIR_CAPABLE` and `WX_FLAG_RSC_CAPABLE`.
- `wx_set_coalesce` applies device-type-specific ITR limits (`WX_SP_MAX_EITR`, `WX_AML_MAX_EITR`, `WX_EM_MAX_EITR`) and toggles adaptive moderation and RSC.
- `wx_get/set_rxfh`, `wx_get/set_rxfh_fields` expose RSS indirection/key/hash-field configuration, backed by `wx_store_reta`, `wx_store_rsskey`, and `wx_config_rss_field`.
- `wx_get_ts_info` and `wx_get_ptp_stats` surface PTP timestamping capabilities and counters.

Dependencies:
- Uses shared hardware/library entry points from `wx_hw.c` and `wx_lib.c`: `wx_update_stats`, `wx_write_eitr`, `wx_rss_indir_tbl_entries`, `wx_store_reta`, `wx_store_rsskey`, `wx_config_rss_field`.
- Relies heavily on kernel phylink helpers (`phylink_ethtool_*`) and ethtool helper formatting APIs.
- Reads and mutates feature/behavior flags in `wx->flags`, queue/vector arrays, and PTP state in `struct wx`.

Integration role:
- This is the user-visible control/observability layer for the shared driver core.
- It translates internal queue/RSS/RSC/PTP state into standardized ethtool interfaces, including VF-specific ops setup via `wx_set_ethtool_ops_vf`.

Risks:
- `WX_NUM_RX_QUEUES` is aliased to `netdev->num_tx_queues`; comments admit this is a workaround, so stats/reporting assume symmetric queue allocation.
- `wx_get_drvinfo` adds Flow Director stats to `n_stats` but not RSC stats, while other stat paths include both; this looks like a possible count mismatch risk.
- `wx_set_channels` insists `other_count == 1`; callers expecting zero/non-MSI-X behavior may hit `-EINVAL`.
- RSS setters do not validate indirection entries against queue count here; correctness depends on lower layers and caller behavior.

Study notes:
- Good file to trace management-plane behavior: almost every runtime-tunable datapath feature has an ethtool entry here.
- The VF `ethtool_ops` are intentionally minimal and omit setters/state-changing operations.
