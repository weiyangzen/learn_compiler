# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/netdev.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/netdev.h`
- Purpose: central shared types for WILC netdev/cfg80211/HIF layers.
- Important symbols: `struct wilc`, `struct wilc_vif`, `struct wilc_priv`, per-driver locks/completions/queues, static 2.4 GHz channel/rate tables, multicast/PMKID constants, and `wilc_for_each_vif` SRCU iterator.
- Integration role: analogous to `mt7601u.h` for the WILC stack; almost every WILC source includes it directly or indirectly.
- Risks: driver-wide state is dense and concurrency-heavy; `wilc_for_each_vif` requires caller SRCU discipline; interface/channel/rate tables here directly determine wiphy capabilities exposed in `cfg80211.c`.
- Study notes: `struct wilc` is the top-level object to understand lifecycle; `struct wilc_vif` holds per-interface state including HIF, cfg80211, monitor, auth, and BSS tracking.
