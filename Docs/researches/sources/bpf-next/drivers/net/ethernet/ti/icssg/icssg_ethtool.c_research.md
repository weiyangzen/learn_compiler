# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_ethtool.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_ethtool.c`
- Purpose: implements `ethtool_ops` for driver info, PHY settings, EEE, timestamp capability reporting, statistics, coalescing, channel count control, and RMON histograms.
- Important symbols: `icssg_ethtool_ops`; `emac_get_sset_count()/get_strings()/get_ethtool_stats()` expose MIIG and optional PA stats; `emac_set_channels()` changes `emac->tx_ch_num` only while interface is down; `emac_get_rmon_stats()` derives histogram/RMON data by stat-name lookup.
- Dependencies: delegated PHY operations use generic PHY ethtool helpers; timestamp info depends on `icss_iep_get_ptp_clock_idx`; stat lists come from `icssg_stats.h`; channel limits depend on `PRUETH_MAX_TX_QUEUES` and `is_sr1`.
- Integration role: user-space observability and tuning layer on top of `prueth_emac` state, especially queue/coalesce settings later consumed during open and TX pacing.
- Risks: channel changes are mostly just state updates and assume later reopen/reinit will honor them; SR1 hides one extra firmware management TX channel by adding/subtracting one, which is easy to misunderstand; `emac_get_rmon_stats()` repeatedly does string-based lookups, so correctness depends on stat naming staying aligned.
- Study notes: non-standard stats exclude entries flagged `standard_stats`; PA stats disappear cleanly when `pa_stats` regmap is absent.
