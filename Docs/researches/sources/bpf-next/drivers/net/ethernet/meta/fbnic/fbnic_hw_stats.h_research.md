# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.h

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.h`
- Purpose: defines the software-side hardware statistics data model and exported stat APIs.
- Important symbols/configuration: `struct fbnic_stat_counter` stores the accumulated value plus previous raw register state and a `reported` flag; block structs mirror hardware domains (`phy`, `mac`, `tmi`, `tti`, `rpc`, `rxb`, `hw_q`, `pcie`); `struct fbnic_hw_stats` embeds the aggregate plus a spinlock.
- Dependencies: `FBNIC_PCS_MAX_LANES`, `FBNIC_MAX_QUEUES`, and RXB queue-count constants from `fbnic_csr.h`; ethtool RMON limits for MAC histograms.
- Integration role: shared schema for `fbnic_hw_stats.c`, ethtool stat extraction, pause/MAC/PHY reporting, and PCIe debugfs output.
- Risks: offset-based stat extraction in `fbnic_ethtool.c` depends on these structs remaining layout-stable. The note comments matter: several MAC-oriented structs are not refreshed by generic `fbnic_get_hw_stats()`.
- Study notes: this file is best read alongside `fbnic_ethtool.c`’s `fbnic_stat` tables to see which subfields are exposed to userspace.
