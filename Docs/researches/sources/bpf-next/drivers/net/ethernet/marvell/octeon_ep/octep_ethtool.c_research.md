# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ethtool.c

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_ethtool.c`
- Purpose: exposes driver, stats, link settings, and channel information through ethtool.
- Important symbols: stat string tables, `octep_get_ethtool_stats()`, the large `OCTEP_SET_ETHTOOL_LINK_MODES_BITMAP` macro, `octep_get_link_ksettings()`, and `octep_set_link_ksettings()`.
- Dependencies/integration: pulls live firmware-managed stats and link info via `octep_ctrl_net_*` calls, combines those with host-side per-queue counters from `oct->stats_iq/oq`, and installs `octep_ethtool_ops` on the netdev.
- Risks: stats and channel reporting iterate `OCTEP_MAX_QUEUES` in some paths but string counts use active queue count, so consistency depends on `OCTEP_MAX_QUEUES` matching allocated stats exposure expectations; setter logic compares `cmd->base.autoneg` against `link_info->autoneg` even though the latter is a bitfield, not just enable/disable.
- Study notes: advertised/supported mode translation is explicit and one-way; supported modes come from firmware bitmaps, then are mapped onto kernel ethtool link-mode bitmaps before optional reconfiguration requests are sent back.
