# Research: sources/bpf-next/drivers/md/bcache/request.c

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/request.c`
Purpose: main I/O front end for cached and flash-only devices, covering bypass decisions, cache lookup, cache-miss fill, write caching/writeback, and detached-device fallback.
Important symbols/configuration: `struct search` orchestrates a request; `struct data_insert_op` drives cache insertion; key entry points are `cached_dev_submit_bio()` and `flash_dev_submit_bio()`. Bypass policy uses `check_should_bypass()`, congestion via `bch_get_congested()`, and sequential-I/O tracking.
Dependencies/integration: reads search the btree via `bch_btree_map_keys()`; cache fills and writes go through `bch_data_insert()` and journaling; moving GC/writeback overlap is screened through `keybuf` helpers.
Risks: many asynchronous branches share `s->iop.status` and recovery flags; cache-miss placeholder insertion depends on sequence-checked write-lock upgrade; dirty-cache read failures are intentionally not recovered from backing storage because returned data might be stale.
Study notes: follow requests as closure pipelines rather than simple function calls; the same insertion machinery is reused for normal writes, cache-miss fills, writeback, and moving GC.
