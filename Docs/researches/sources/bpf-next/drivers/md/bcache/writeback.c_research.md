# Research: sources/bpf-next/drivers/md/bcache/writeback.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/writeback.c`
- Purpose: Background writeback engine for dirty cached data, including rate computation, delayed rate updates, dirty-key scanning, ordered read-from-cache then write-to-backing flow, and dirty-sector initialization.
- Important symbols/configuration: `__calc_target_rate()` computes per-backing-device dirty budget share; `__update_writeback_rate()` is the PI-like controller, with extra fragmentation-based proportional override; `update_writeback_rate()` is the delayed work driver; `read_dirty()` batches dirty extents and launches async read/write closures; `bch_writeback_thread()` is the long-lived worker; `bch_sectors_dirty_init()` reconstructs dirty accounting from btree state.
- Dependencies/integration: Integrates with btree iteration/keybufs, closure framework, workqueues, block-layer bios, dirty accounting helpers in `writeback.h`, and cache-set GC triggers. Tracepoint `trace_bcache_writeback()` marks per-key activity.
- Risks: Concurrency is dense: writeback thread, delayed work, detach, cache-set shutdown, and superblock state transitions interact. The dirty I/O pipeline encodes error signaling by clearing `KEY_DIRTY`, which is subtle. Dirty-count initialization uses multiple kthreads and root traversal, so lifetime and locking around `c->root` matter.
- Study notes: Separate control plane from data plane. Control plane is the rate controller and delayed work. Data plane is `read_dirty_submit()` -> `write_dirty()` -> `write_dirty_finish()`. The fragmentation-aware rate override is one of the more nontrivial policy additions.
