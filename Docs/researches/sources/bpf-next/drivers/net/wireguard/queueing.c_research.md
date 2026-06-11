# Research: sources/bpf-next/drivers/net/wireguard/queueing.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/queueing.c`
Purpose: queue primitive implementations for per-CPU crypto workers, bounded ptr-ring crypto queues, and the custom multi-producer/single-consumer `prev_queue`. Important symbols: `wg_packet_queue_init/free`, `wg_prev_queue_init/enqueue/dequeue`.
Dependencies/integration: foundational for send/receive parallel crypto and per-peer ordered serialization. Risks/study notes: `prev_queue` depends on `struct sk_buff` member offsets via `BUILD_BUG_ON`; queue correctness is lock-free/minimal-lock and sensitive to memory-ordering helpers.
