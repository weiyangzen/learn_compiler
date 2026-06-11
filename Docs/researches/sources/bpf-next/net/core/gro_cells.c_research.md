# Research: sources/bpf-next/net/core/gro_cells.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/gro_cells.c`
Purpose: per-CPU GRO handoff queues for drivers/virtual devices that want deferred NAPI-based GRO processing. Important symbols: `struct gro_cell` combines an skb queue, private NAPI instance, and local BH lock; `gro_cells_receive()` enqueues packets on the current CPU’s cell or falls back to `netif_rx()` when GRO is unsuitable; `gro_cell_poll()` drains queued skbs into `napi_gro_receive()`; `gro_cells_init()` allocates per-CPU cells and registers NAPI; `gro_cells_destroy()` disables NAPI, purges queues, and defers `free_percpu()` via RCU. Dependencies/config: depends on per-CPU allocation, local locks, NAPI scheduling, `net_hotdata.max_backlog`, and device admin state. Integration role: lightweight GRO staging mechanism reused by devices that cannot directly run GRO in their receive context. Risks/study notes: backlog drops increment device drop stats; destroy path deliberately avoids blocking network teardown when possible; queue access correctness depends on the per-cell BH lock discipline.
