# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ethtool.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ethtool.c`
- Purpose: implements ethtool identity, link settings, and statistics for the v2 driver.
- Important symbols/config: base stats come from `struct xge_pdata.stats`; extended MAC counters are described by `gstrings_extd_stats` and read via `xge_rd_csr`.
- Dependencies/integration: hooks into phylib for `get/set_link_ksettings`; `xge_set_ethtool_ops` installs the ops table in probe.
- Risks/study notes: `gstrings_extd_stats` is a mutable file-global accumulator, so multiple devices would share counter state; extended counters are blindly accumulated with no masks or wrap handling, unlike the older xgene driver.
