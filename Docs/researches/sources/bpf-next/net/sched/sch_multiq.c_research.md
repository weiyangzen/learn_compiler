# Research: sources/bpf-next/net/sched/sch_multiq.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_multiq.c`
- Purpose: implements `multiq`, a multiqueue scheduler that maps packets to per-hardware-queue child qdiscs and dequeues round-robin across available queues.
- Important symbols/config: `struct multiq_sched_data`, `multiq_classify()`, `multiq_tune()`, `multiq_enqueue()/dequeue()/peek()`, `bands`, `max_bands`, `curband`.
- Core flow: classification uses `tcf_classify()` plus `skb_get_queue_mapping()`; enqueue forwards to the selected child qdisc; dequeue rotates `curband` and skips `netif_xmit_stopped()` queues to avoid head-of-line blocking.
- Dependencies: tcf filter/block APIs, per-TX-queue status via `netdev_get_tx_queue()` and `netif_xmit_stopped()`, per-band child qdiscs created with `pfifo_qdisc_ops`.
- Integration role: qdisc id `"multiq"` provides class IDs per band/queue and can be retuned to current `real_num_tx_queues`.
- Risks: queue mapping fallback goes to band 0 when out of range; `multiq_tune()` dynamically purges/replaces child qdiscs across lock boundaries; only the root qdisc owns a filter block.
- Study notes: compare with `prio`: `multiq` is hardware-queue-aware and round-robin on dequeue, whereas `prio` is strict-priority and logical-band oriented.
