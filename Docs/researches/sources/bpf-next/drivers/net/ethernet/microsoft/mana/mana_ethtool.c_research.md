# Research: sources/bpf-next/drivers/net/ethernet/microsoft/mana/mana_ethtool.c

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/microsoft/mana/mana_ethtool.c`
- Purpose: ethtool control/statistics layer for MANA, exposing queue counts, RSS state, coalescing, ring sizes, link settings, and a large set of driver/hardware/PHY counters.
- Important symbols/configuration: static descriptor tables `mana_eth_stats`, `mana_hc_stats`, `mana_phy_stats` define exported stat names by struct offsets; `mana_get_ethtool_stats` snapshots per-queue `u64_stats` and actively refreshes PHY stats via `mana_query_phy_stats`; `mana_set_rxfh`, `mana_set_channels`, `mana_set_ringparam`, and `mana_set_coalesce` all reprogram live hardware by calling back into `mana_config_rss`, `mana_detach`, `mana_attach`, and pre-allocation helpers.
- Dependencies: relies on `struct mana_port_context`/stats layouts from `mana.h`, the queue/ring management exported by `mana_en.c`, and standard ethtool/netlink extack APIs.
- Integration role: user-facing configuration shim over the core driver. It translates ethtool operations into detach/reattach cycles or RSS steering updates and publishes both software-maintained and hardware-polled counters.
- Risks: setter paths mutate live driver state and sometimes stage changes in-memory before reconfiguration, so rollback behavior matters (`mana_set_rxfh` explicitly restores state on failure; ring/channel changes depend on successful detach/attach). `mana_get_ethtool_stats` returns early when the port is down, so tooling may see sparse data.
- Study notes: this file is mostly a thin façade; understanding it requires mapping each setter to the corresponding control path in `mana_en.c`. The stats naming tables are also the ABI surface for userspace scripts.
