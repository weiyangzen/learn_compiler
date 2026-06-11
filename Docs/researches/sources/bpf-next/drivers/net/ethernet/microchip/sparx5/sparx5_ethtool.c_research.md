# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_ethtool.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_ethtool.c`
Purpose: ethtool stats/timestamp/pause/link-settings support plus background counter collection. Important symbols: `sparx5_update_counter()` extends wrapping 32-bit HW counters into 64-bit software counters; the long `enum sparx5_stats_entry` defines stable stat indexes; helpers split collection across BASER device blocks, ASM blocks, ANA_AC port policer stats, and XQS queue stats; `sparx5_stats_init()` allocates storage and starts delayed work. Dependencies/integration: tied to `sparx5_port`/`phylink`, PTP clock presence, many register blocks, and the driver workqueue. Risks/study notes: stats exposure depends on periodic refresh, so `get_stats64()` returns cached values; BASER vs ASM branch selection is fundamental for correct register access; `sparx5_stats_layout` only exposes a subset of the internal counter index space.
