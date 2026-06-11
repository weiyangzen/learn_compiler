# Research: sources/bpf-next/drivers/md/dm-vdo/vio.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/vio.c`
- Purpose: VDO I/O object implementation: bio allocation/reset, metadata VIO construction, pooled VIO management, physical-block translation, and VDO-specific bio accounting/error logging.
- Important symbols/configuration: private `struct vio_pool` manages preallocated `pooled_vio` objects and backing buffers; `allocate_vio_components()` initializes embedded metadata VIOs; `create_multi_block_metadata_vio()` heap-allocates standalone metadata VIOs; `vio_reset_bio_with_size()` rebuilds bio vectors over aligned buffers.
- Pool behavior: `make_vio_pool()` allocates a single backing buffer and one VIO per slice; `acquire_vio_from_pool()` is asynchronous and queues waiters if depleted; `return_vio_to_pool()` either wakes a queued waiter directly or returns the entry to `available`.
- Error/stats path: `update_vio_error_stats()` increments VDO error counters with rate-limited logging; `vio_record_metadata_io_error()` formats operation-specific context; `vdo_count_bios()` and `vdo_count_completed_bios()` maintain atomic request statistics by class.
- Dependencies: `memory-alloc.h`, `io-submitter.h`, `vdo.h`, Linux `bio`/`blkdev`/ratelimit helpers, and the wait-queue abstraction used by pools.
- Integration role: all metadata and pooled data-path I/O funnels through this layer, giving higher VDO modules a uniform completion/bio setup model plus consistent accounting.
- Risks: thread affinity on pools is enforced only by assertions; `vio_reset_bio_with_size()` assumes VDO-allocated/aligned buffers and silently clamps oversize requests after an assertion failure; pool release requires no outstanding waiters/busy users at teardown.
- Study notes: pair this with `vio.h`; the most useful paths are `allocate_vio_components()`, `vio_reset_bio_with_size()`, and pool acquire/return flow.
