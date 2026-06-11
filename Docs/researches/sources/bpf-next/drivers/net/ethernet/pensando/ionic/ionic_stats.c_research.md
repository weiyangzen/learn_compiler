# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_stats.c

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_stats.c`
- Purpose: defines the driver’s software-visible statistics groups and implements name/count/value extraction for ethtool-style reporting.
- Important symbols: descriptor arrays `ionic_lif_stats_desc`, `ionic_port_stats_desc`, `ionic_tx_stats_desc`, `ionic_rx_stats_desc`; aggregators `ionic_get_lif_stats`, `ionic_sw_stats_get_*`; exported table `ionic_stats_groups`.
- Dependencies: `ionic_stats.h` descriptor macros, per-queue stats arrays on `struct ionic_lif`, `ionic_get_stats64`, and port stats from `lif->ionic->idev.port_info->stats`.
- Integration role: converts internal counter layouts into a stable string/value ordering. `ionic_stats_groups` is the dispatch table other code can iterate to populate ethtool output.
- Risks: `MAX_Q(lif)` uses `real_num_tx_queues` for both Tx and Rx traversal, so queue symmetry is assumed; stats are read locklessly and are snapshot/best-effort rather than strongly synchronized.
- Study notes: software LIF stats are aggregated first, then raw little-endian port stats are read directly, then per-Tx/per-Rx queue counters are appended. String order and value order are deliberately identical.
