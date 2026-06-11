# Research: sources/bpf-next/net/ethtool/tsinfo.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/tsinfo.c`
- Purpose: reports timestamping capabilities, optionally with stats, and supports dump iteration across netdev and PHY-linked timestamp providers.
- Important symbols: `tsinfo_parse_request()`, `tsinfo_prepare_data()`, `tsinfo_fill_reply()`, dump helpers `ethnl_tsinfo_dumpit/start/done()`, and shared parser `ts_parse_hwtst_provider()`.
- Dependencies/integration: uses `__ethtool_get_ts_info()`, `ethtool_get_ts_info_by_phc()`, PHY topology helpers, driver `get_ts_info` / `get_ts_stats`, and generic dump infra.
- Risks/study notes: dump mode walks multiple logical providers per netdev: all supported netdev qualifiers first, then PHY providers from link topology. Reply builder conditionally exposes provider/source/phyindex based on `phc_index` and `phc_source`. Stats are only populated when `ETHTOOL_FLAG_STATS` is set.
