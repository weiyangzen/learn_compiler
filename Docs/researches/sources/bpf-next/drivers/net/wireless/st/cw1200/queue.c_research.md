# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/queue.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/queue.c`
- Implements the driver’s O(1) TX queue subsystem with built-in item allocator, pending tracking, packet IDs, queue GC, and per-link occupancy accounting.
- Important abstractions are `cw1200_queue_item` (private), `cw1200_queue`, and `cw1200_queue_stats`. Public operations cover init/deinit, enqueue/dequeue, requeue, remove, lookup by packet ID, queue lock/unlock, timestamp extraction, and “is empty” checks.
- The queue encodes packet identity as queue generation + queue id + item generation + item id. This lets completion/requeue paths validate stale IDs.
- Depends on mac80211 queue stop/wake APIs, PM stay-awake logic, debug counters, and the shared queue/priv structs.
- Integration role: this is the software TX scheduler backing WSM TX selection, flush logic, direct probe work, and AP power-save buffering coordination.
- Risks/study notes: expired-item GC copies metadata with `kmemdup(..., GFP_ATOMIC)` and `BUG_ON(!gc_item)`, so low-memory GC can panic. Overfull detection intentionally stops mac80211 queues early to preserve transport headroom.
