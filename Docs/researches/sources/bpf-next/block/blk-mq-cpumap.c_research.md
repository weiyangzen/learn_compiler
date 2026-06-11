# Research: sources/bpf-next/block/blk-mq-cpumap.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-cpumap.c`
- Purpose: helpers for sizing and building CPU-to-hardware-queue maps for blk-mq.
- Important symbols: `blk_mq_num_possible_queues()`, `blk_mq_num_online_queues()`, `blk_mq_map_queues()`, `blk_mq_hw_queue_to_node()`, `blk_mq_map_hw_queues()`.
- Mapping behavior: default mapping uses `group_cpus_evenly()` and falls back to queue 0-offset assignment for all possible CPUs if grouping fails. Device-aware mapping consults `dev->bus->irq_get_affinity`.
- Integration role: used during queue-map setup and NUMA placement of hctx resources.
- Risks: fallback mapping can discard IRQ/topology locality. Reverse lookup in `blk_mq_hw_queue_to_node()` is linear and meant only for init time.
- Study notes: this file is policy-lite; the interesting decision point is whether the bus supplies IRQ affinity or the block layer has to synthesize a mapping.
