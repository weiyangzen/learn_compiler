# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_counter.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_counter.c`
- Purpose: shared hardware counter block allocator and asynchronous stats polling/cache for Prestera ACL and related clients.
- Important symbols: `struct prestera_counter`, `prestera_counter_block`, `prestera_counter_get()/put()`, `prestera_counter_stats_work()`, `prestera_counter_stats_get()`.
- Dependencies: hardware counter operations from `prestera_hw.h`, ACL client mapping, delayed work, `idr`, refcounts, and mutexes.
- Integration role: provides reusable counter IDs/blocks to action code and periodically harvests hardware stats into a software cache with batched reads.
- Risks: polling is stateful (`curr_idx`, `is_fetching`, `total_read`) and concurrent with allocation/free; the `COUNTER_FLAG_INVALID` path handles counters allocated during an in-flight update and is easy to break. `stats_get()` clears stats after read, so semantics are consume-on-read rather than cumulative.
- Study notes: understand the two-level ownership model: counter object owns block list; each block owns an IDR namespace and cached stats array.
