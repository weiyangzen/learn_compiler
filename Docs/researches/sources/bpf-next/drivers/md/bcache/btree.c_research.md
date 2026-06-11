# Research: sources/bpf-next/drivers/md/bcache/btree.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/btree.c`
Purpose: core bcache btree implementation covering node read/write I/O, in-memory node cache, allocation/reuse, insertion/splitting, full and initial GC, root walking helpers, and keybuf scans.
Important symbols/configuration: `btree_io_wq`; `struct btree` dirty/write/journal-flush flags; `mca_*` cache management; `bch_btree_node_get()`, `bch_btree_insert()`, `btree_split()`, `bch_btree_gc()`, `bch_btree_check()`; GC pacing via `MAX_GC_TIMES_SHIFT`, `GC_SLEEP_MS*`, `GC_NODES_MIN`.
Dependencies/integration: uses `bch_btree_*` keyset helpers, extent/btree key ops from `extents.c`, `bch_submit_bbio()` from `io.c`, journaling refs/flush coordination from `journal.c`, and cache/bucket metadata from `bcache.h`.
Risks: concurrency is delicate around `lock`, `write_lock`, `io_mutex`, RCU hash lookup, and journal-flush races; several retry loops spin with `udelay(1)`; insertion/GC correctness depends on reserve guarantees and exact journal pin handoff; many TODOs indicate known fragility around errors, writeback ordering, and GC.
Study notes: follow the lifecycle `node_get -> read_done -> map/insert -> leaf dirty or node write -> journal pin release`; the memory cache (“mca”) is a reserve-backed eviction system, not just an LRU; GC both marks bucket reachability and may rewrite/coalesce nodes.
