# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.h`
- Purpose: ethtool support declarations and stats-offset helper macros.
- Important symbols/config: `HBG_STATS_FIELD_OFF`, `HBG_STATS_R`, `HBG_STATS_U`; exported `hbg_ethtool_set_ops()` and `hbg_update_stats()`.
- Dependencies/integration: macros rely on `struct hbg_stats` layout from `hbg_common.h`; used by ethtool and diagnose code.
- Risks/study notes: offset-based access is efficient but layout-sensitive, so reordering `struct hbg_stats` would affect all offset tables.
