# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_ethtool.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_ethtool.c`
Purpose: VF ethtool support for stats, link modes, and channel counts. Key symbols/config: stats string tables, `octep_vf_get_ethtool_stats()`, `OCTEP_VF_SET_ETHTOOL_LINK_MODES_BITMAP`, `octep_vf_get_link_ksettings()`, and `octep_vf_get_channels()`. Dependencies/integration: fetches live interface stats and link info through VF mailbox-backed helpers in `octep_vf_main.c`, and translates driver link-mode bitmaps into standard ethtool bitmaps. Risks/study notes: `get_sset_count()` advertises stats only for active queues, but `get_ethtool_stats()` iterates TX stats over `OCTEP_VF_MAX_QUEUES`, which can mis-size the exported stats array and is a strong review target.
