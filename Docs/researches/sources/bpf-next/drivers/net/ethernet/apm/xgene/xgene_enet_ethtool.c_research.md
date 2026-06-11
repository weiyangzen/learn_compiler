# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_ethtool.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_ethtool.c`
- Purpose: ethtool support for the original X-Gene driver, including standard stats, hardware extended stats, link settings, and pause-parameter control.
- Important symbols/config: `gstrings_stats`, `gstrings_extd_stats`, `xgene_get_extd_stats`, and pause handling through `pdata->mac_ops`; link-setting behavior varies by PHY mode.
- Dependencies/integration: pulls MAC statistics via `xgene_enet_rd_stat`, phylib for RGMII/SGMII-managed links, and MAC ops for pause configuration and drop counters.
- Risks/study notes: extended stats include errata compensation and manual subtractions, so interpretation depends on hardware mode and counter behavior; underflow or wrap handling is not obvious in the visible code.
