# Research: sources/bpf-next/net/ethtool/strset.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/strset.c`
- Purpose: implements ethtool string-set enumeration, both globally defined sets and per-device dynamic sets, with an optional counts-only mode.
- Important symbols: `info_template[]`, `strset_parse_request()`, `strset_prepare_set()`, `strset_fill_set()`, `ethnl_strset_request_ops`. `struct strset_info` tracks whether strings are per-device and whether they must be freed.
- Dependencies/integration: draws static strings from many exported arrays (`netdev_features_strings`, `rss_hash_func_strings`, stats name arrays, timestamping names) and dynamic strings from `ethtool_ops->{get_sset_count,get_strings}` or PHY-specific `ethtool_phy_ops`.
- Risks/study notes: request filtering uses a 32-bit bitmask, guarded by `BUILD_BUG_ON(ETH_SS_COUNT >= 32)`. `allow_nodev_do = true` enables device-less requests, but per-device set IDs are rejected without a device. Cleanup is required because dynamic string arrays are heap-allocated per included set.
