# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_stats.c

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_stats.c`
- Purpose: reads, clears, accumulates, and periodically refreshes ICSSG MIIG and PA statistics.
- Important symbols: `emac_update_hardware_stats()`, `icssg_stats_work_handler()`, `emac_get_stat_by_name()`.
- Dependencies: stat descriptors from `icssg_stats.h`; regmap access to `miig_rt` and optional `pa_stats`; `stats_base[]` selects per-slice MMIO windows.
- Integration role: feeds ethtool stats/RMON and background maintenance via delayed work.
- Risks: `emac_get_stat_by_name()` indexes `emac->stats` by `offset / sizeof(u32)` after matching by name, while the update path indexes sequentially by descriptor position; this only works if the descriptor table order exactly matches the struct field offsets with no gaps. MII mode TX stats are remapped to the opposite slice only for a certain offset range, so future stat additions in that range must preserve assumptions.
- Study notes: MIIG counters are clear-on-read, implemented by reading then writing back the same value; TX byte stats are adjusted by subtracting `tx_pkt_cnt * 8`, presumably removing preamble overhead.
