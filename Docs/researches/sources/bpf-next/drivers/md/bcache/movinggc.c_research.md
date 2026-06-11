# Research: sources/bpf-next/drivers/md/bcache/movinggc.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/movinggc.c`
Purpose: moving/copying garbage collector that relocates live extents out of sparsely used buckets selected after mark GC.
Important symbols/configuration: `moving_pred()` filters keys whose buckets have `GC_MOVE`; `struct moving_io` chains read-then-reinsert replace I/O; `bch_moving_gc()` builds a heap of candidate buckets based on `GC_SECTORS_USED`.
Dependencies/integration: uses `keybuf` scanning from btree code, `bch_data_insert()` from request path for reinsertion, and bucket GC marks from the main GC pass.
Risks: relocation is asynchronous and bounded by `moving_in_flight`; stale-pointer detection after read can fail a move; correctness relies on replace inserts rather than ordinary journaled writes.
Study notes: this is not the mark/sweep GC itself; it is a compaction pass run after `bch_btree_gc_finish()` to free fragmented buckets opportunistically.
