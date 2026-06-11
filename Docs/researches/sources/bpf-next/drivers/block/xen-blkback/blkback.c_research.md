# Research: sources/bpf-next/drivers/block/xen-blkback/blkback.c

Source group: `group-001069-badec2ec3b93`
Grouped report: `Docs/researches/groups/group-001069-badec2ec3b93_research.md`

## `sources/bpf-next/drivers/block/xen-blkback/blkback.c`
Purpose: Xen block backend data path. It consumes frontend ring requests, maps guest grant references into backend pages, translates them into Linux bios/discard operations, and posts Xen ring responses.

Important symbols/configuration:
- Tunables: `max_buffer_pages`, `max_pgrants`, `pgrant_timeout`, `xenblk_max_queues`, `xen_blkif_max_ring_order`, `log_stats`.
- Scheduler/worker core: `xen_blkif_schedule()`, `do_block_io_op()`, `dispatch_rw_block_io()`, `dispatch_discard_io()`.
- Persistent grant cache management: `add_persistent_gnt()`, `get_persistent_gnt()`, `put_persistent_gnt()`, `purge_persistent_gnt()`, `free_persistent_gnts()`.
- Grant map/unmap machinery: `xen_blkbk_map()`, `xen_blkbk_unmap()`, `xen_blkbk_unmap_and_respond()`.
- Ring response emission is centralized in `make_response()`.

Dependencies:
- Tied to Xen event channels, grant-table APIs, XenBus transactions, Xen ring macros, Linux bio/block APIs, and types declared in `common.h`.
- Assumes one backend thread per ring; several helpers explicitly rely on that single-threaded execution model.

Integration role:
- `xen_blkif_be_int()` just wakes the per-ring worker; the worker drains ring requests, tracks pending request objects, and periodically purges persistent grants / shrinks the page cache.
- Read/write requests are converted into one or more bios after `xen_vbd_translate()` validates access and `xen_blkbk_map_seg()` maps foreign memory.
- Completion is asynchronous: bios call `end_block_io_op()`, which decrements `pendcnt`; the last completion triggers unmap + ring response.

Risks:
- Foreign-memory lifecycle is the hard part. Persistent grant caching mixes rb-tree ownership, async purge work, and interrupt-context `put_persistent_gnt()`.
- Error paths are dense: partial map failures, malformed indirect descriptors, misaligned I/O, and backend access-denied cases all must unmap and respond correctly.
- `dispatch_rw_block_io()` can split one Xen request into multiple bios and relies on `pendcnt` for correct finalization.
- The code uses `BUG_ON` in several grant/unmap paths, so invariant violations are fatal, not recoverable.

Study notes:
- Follow a single request through `__do_block_io_op()` -> request decoding -> `dispatch_rw_block_io()` -> `submit_bio()` -> `end_block_io_op()` -> `xen_blkbk_unmap_and_respond_callback()`.
- Persistent grants are an optimization layer over normal grant mapping; understanding the active/inactive/LRU behavior is key to backend performance.
- The protocol translation helpers (`blkif_get_x86_32_req()`, `blkif_get_x86_64_req()`) exist because frontend ring layout differs by guest ABI.
