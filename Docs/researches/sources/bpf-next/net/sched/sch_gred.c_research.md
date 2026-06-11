# Research: sources/bpf-next/net/sched/sch_gred.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_gred.c`
Purpose: implements `gred`, a Generic RED qdisc supporting multiple virtual queues (DPs), optional RIO/WRED behavior, and per-VQ or global RED/ECN flags.

- State is split between per-virtual-queue `struct gred_sched_data` and qdisc-wide `struct gred_sched`. `tab[MAX_DPs]` indexes VQs, `def` selects default DP, `flags` switch WRED/RIO modes, and `opt` stores hardware offload state.
- Enqueue maps `skb->tc_index` low bits to a DP via `tc_index_to_dp()`. If no matching VQ exists, packets can fall through to plain FIFO behavior when no default VQ is configured. Otherwise it computes RED average queue, optionally combines lower-priority qavgs in RIO mode, and decides between enqueue, ECN mark, or drop using `red_action()`.
- Dequeue is simple head dequeue plus per-VQ backlog/idling updates; the underlying queue storage is the parent qdisc queue, while RED state is maintained per VQ.
- Reconfiguration is split between `gred_change_table_def()` for qdisc-wide DP table properties and `gred_change_vq()`/`gred_change()` for individual VQ curves and flags. Validation for nested VQ attributes is extensive (`gred_vqs_validate()`).
- Offload support is substantial: `gred_offload(TC_GRED_REPLACE/DESTROY)` exports the full virtual-queue table, and `gred_offload_dump_stats()` merges hardware stats back into software-visible counters.
- Risks: mode interactions are subtle. WRED shares qavg/idleness across queues; RIO aggregates lower-priority qavg into higher-priority decisions. The same file also supports both global RED flags and per-VQ overrides, with explicit validation to prevent mixed inconsistent states. DP shadowing cleanup after `DPs` shrink is another place to watch.
- Study notes: this file is a good reference for a legacy but feature-rich netlink schema with nested virtual-queue metadata and offload round-tripping.
