# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_ethtool.c

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_ethtool.c`
- Purpose: ethtool control and stats surface for ENA, including queue/channel tuning, RSS configuration, interrupt moderation, LLQ ring params, PHC exposure, and stats export.
- Important symbols: stat descriptor tables built via `ENA_STAT_*` macros; collection path `ena_get_stats()` plus string generation path `ena_get_strings()`; ops handlers for coalescing, ring params, RSS indirection/hash fields, channels, tunables, and timestamp info.
- Dependencies: uses `ena_netdev.h`, `ena_xdp.h`, `ena_phc.h`, and many `ena_com_*` feature-query/config APIs; relies on ethtool helpers like `ethtool_puts`, `ethtool_sprintf`, and new kernel ring/coalesce parameter structs.
- Integration role: this is the operator-facing configuration layer on top of ENA adapter state. It translates driver/internal capabilities into standardized ethtool counts, names, and setters, and triggers queue reconfiguration through `ena_update_queue_params()` / `ena_update_queue_count()`.
- Risks: stat offsets assume all referenced stats structs are `u64`-dense; hardware metric exposure changes based on capability bits, so count/string/data paths must stay aligned; ringparam LLQ validation only permits the two computed inline-header sizes.
- Study notes: the most revealing paths are `ena_get_hw_stats_count()`, `ena_set_ringparam()`, and RSS conversion helpers `ena_flow_hash_to_flow_type()` / `ena_flow_data_to_flow_hash()`.
