# Research: sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac_ethtool.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac_ethtool.c`
Purpose: ethtool hooks for PA Semi MAC statistics, ring reporting, and message-level control.

Important symbols/configuration: `ethtool_stats_keys[]` defines 33 exported stat names; `pasemi_mac_get_ethtool_stats()` reads RX drop count from DMA status and 32 MAC RMON counters; `pasemi_mac_ethtool_get_ringparam()` converts internal descriptor-entry counts into packet-oriented pending counts.

Dependencies: Linux ethtool core plus PA Semi DMA/MMIO accessors and `pasemi_mac.h`.

Integration role: plugs into `dev->ethtool_ops` from probe, exposing driver observability and PHY-managed link ksettings via generic PHY helpers.

Risks: `get_ringparam` dereferences `mac->tx` and `mac->rx` directly, so ethtool behavior depends on rings existing when queried. Stats coverage is fixed to visible RMON layout; no explicit synchronization is done around live register reads.

Study notes: RMON index order in `ethtool_stats_keys[]` matches the `for (i = 0; i < 32; i++)` register walk, so any hardware register reshuffle would silently corrupt stat labeling.
