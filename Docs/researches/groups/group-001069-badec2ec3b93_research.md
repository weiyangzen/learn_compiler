## `sources/bpf-next/drivers/block/ublk_drv.c`
Purpose: Linux `ublk` kernel driver for userspace-backed block devices. It exposes a control misc device (`/dev/ublk-control`), a per-device char device (`ublkcN`) for the userspace server, and a block disk (`ublkbN`) driven through `io_uring` `uring_cmd` requests.

Important symbols/configuration:
- Core state: `struct ublk_device`, `struct ublk_queue`, `struct ublk_io`, `struct ublk_uring_cmd_pdu`.
- Feature gates are heavily flag-driven via `ub->dev_info.flags` / `ubq->flags`: zero copy, user copy, auto buffer registration, zoned, integrity, recovery, batch I/O, shared-memory zero-copy.
- Two blk-mq op tables split behavior: `ublk_mq_ops` and `ublk_batch_mq_ops`.
- Control path entrypoint is `ublk_ctrl_uring_cmd()`, data path entrypoints are `ublk_ch_uring_cmd()` and `ublk_ch_batch_io_uring_cmd()`.
- Device lifecycle flows through `ublk_ctrl_add_dev()`, `ublk_ctrl_set_params()`, `ublk_ctrl_start_dev()`, `ublk_stop_dev_unlocked()`, `ublk_ctrl_del_dev()`.

Dependencies:
- Deeply tied to blk-mq, `io_uring` command/task-work APIs, `gendisk`, `maple_tree`, `xarray`, `ida`, and optional zoned/integrity configs.
- UAPI coupling is explicit through `uapi/linux/ublk_cmd.h` and request/feature encodings.

Integration role:
- Bridges blk-mq requests into userspace server completions.
- Supports multiple transport styles: plain copy (`ublk_map_io`/`ublk_unmap_io`), user-copy through `read_iter`/`write_iter`, io_uring registered-bvec zero-copy, and shared-memory PFN matching via maple tree (`ublk_try_buf_match()`).
- Batch mode introduces a fetch-command/event-FIFO scheduler (`ublk_batch_fetch_cmd`, `evts_fifo`, `active_fcmd`) to amortize user/kernel crossings.

Risks:
- Concurrency is the dominant complexity: `cancel_lock`, `evts_lock`, `cancel_mutex`, per-IO locks, and task-work ordering barriers (`smp_mb()`) all guard subtle handoffs.
- IO lifetime/refcounting is nontrivial. `UBLK_REFCOUNT_INIT`, `task_registered_buffers`, `ublk_sub_req_ref()`, and `ublk_io_release()` must stay consistent or requests can leak or complete early.
- Recovery/quiesce/stop paths are delicate because requests, uring commands, and device teardown overlap.
- Shared-memory zero-copy registration/unregistration pins user pages long-term and relies on PFN-range bookkeeping; bugs here would affect memory pinning and mapping safety.

Study notes:
- Read the request lifecycle in order: `ublk_queue_rq()` -> `ublk_setup_iod()` -> `ublk_dispatch_req()` -> userspace completion via `UBLK_IO_COMMIT_AND_FETCH_REQ` -> `__ublk_complete_rq()`.
- Batch mode is effectively a separate scheduler layered over the same request objects.
- The long comment block above `ublk_init_req_ref()` is central for understanding the zero-copy and auto-buffer-registration ownership model.
- Parameter validation (`ublk_validate_params()`) is a good map of what userspace may configure.

## `sources/bpf-next/drivers/block/virtio_blk.c`
Purpose: virtio block frontend driver that maps Linux block requests onto virtqueues and exposes the resulting disk as a standard `gendisk`.

Important symbols/configuration:
- Device state lives in `struct virtio_blk`; per-virtqueue state in `struct virtio_blk_vq`; per-request PDU in `struct virtblk_req`.
- Module params tune topology and queueing: `num_request_queues`, `poll_queues`, `queue_depth`.
- Request building centers on `virtblk_setup_cmd()`, `virtblk_map_data()`, `virtblk_add_req()`, `virtio_queue_rq()`, and `virtio_queue_rqs()`.
- Completion path is `virtblk_done()` for interrupt-driven queues and `virtblk_poll()` for polling queues.
- Zoned support is optional and handled via `virtblk_read_zoned_limits()`, `virtblk_report_zones()`, and zone-specific request/result handling.

Dependencies:
- Uses virtio config/feature negotiation (`virtio_cread_feature`, `virtqueue_add_sgs`, `virtio_find_vqs`), blk-mq, scatterlists, and optional zoned block support.
- Sysfs exposes `serial` and optionally writable `cache_type` when `VIRTIO_BLK_F_CONFIG_WCE` is negotiated.

Integration role:
- Negotiates host capabilities into `queue_limits` in `virtblk_read_limits()`, allocates blk-mq resources in `virtblk_probe()`, and wires queue maps with `virtblk_map_queues()`.
- Handles both ordinary data I/O and control-ish block commands such as GET_ID, discard/write-zeroes/secure erase, flush, and zone management.
- Resize notifications are asynchronous via `virtblk_config_changed()` and `config_work`.

Risks:
- Correct SG accounting matters: request PDUs inline only a small SG count and spill into chained tables.
- Queue stop/requeue behavior on `virtqueue_add_sgs()` failure distinguishes `-ENOSPC` from `-ENOMEM`; getting this wrong hurts forward progress.
- Zoned devices impose stricter validation, including power-of-two zone size assumptions not mandated by the spec.
- Suspend/reset paths free and recreate virtqueues; ordering with queue freeze/quiesce is important to avoid use-after-free.

Study notes:
- `virtblk_setup_cmd()` is the compact opcode translation table from blk request ops to virtio wire commands.
- `virtblk_read_limits()` is the main feature-to-`queue_limits` translator.
- Compare `virtio_queue_rq()` versus `virtio_queue_rqs()` to see the single-request and batched submission styles.
- `virtblk_request_done()` shows the final translation back from virtio status to blk status and special handling for zone append returned LBA.

## `sources/bpf-next/drivers/block/xen-blkback/Makefile`
Purpose: build glue for the Xen block backend module.

Important symbols/configuration:
- `obj-$(CONFIG_XEN_BLKDEV_BACKEND) := xen-blkback.o`
- Composite object sources are `blkback.o` and `xenbus.o`.

Dependencies:
- Build is gated entirely by `CONFIG_XEN_BLKDEV_BACKEND`.

Integration role:
- Declares that the backend implementation is split between request-processing logic (`blkback.c`) and XenBus control/plumbing (`xenbus.c`, not shown).

Risks:
- No runtime logic here; only notable point is that visible backend behavior in this subset is incomplete without `xenbus.o`.

Study notes:
- Treat this as the module composition map for the Xen backend subset.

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

## `sources/bpf-next/drivers/block/xen-blkback/common.h`
Purpose: shared ABI and internal structure definitions for the Xen block backend.

Important symbols/configuration:
- Protocol/ABI definitions for native, x86_32, and x86_64 frontend request layouts.
- Ring type declarations via `DEFINE_RING_TYPES(...)` and `union blkif_back_rings`.
- Core backend structs: `xen_vbd`, `persistent_gnt`, `xen_blkif_ring`, `xen_blkif`, `grant_page`, `pending_req`, `phys_req`.
- Limits/macros: `MAX_INDIRECT_SEGMENTS`, `MAX_INDIRECT_PAGES`, `INDIRECT_PAGES()`, `XEN_BLKIF_REQS_PER_PAGE`.

Dependencies:
- Pulls in Xen public interfaces (`ring.h`, `blkif.h`, protocol headers), Linux block APIs, grant-table APIs, and workqueue/waitqueue primitives.
- Externally references XenBus/backend helpers implemented elsewhere.

Integration role:
- Defines the data model used by `blkback.c`: per-ring worker state, pending-request pools, grant tracking, and protocol conversion structures.
- Also codifies frontend/backend wire compatibility, especially for indirect requests and 32-bit/64-bit packed layouts.

Risks:
- Packed protocol structs are ABI-sensitive; field offsets matter and are preserved with explicit padding.
- `pending_req` is large and fixed-size, with arrays sized to `MAX_INDIRECT_SEGMENTS`; changes here affect memory footprint and batching assumptions.
- Backend refcounting uses `xen_blkif_get()`/`xen_blkif_put()` macros that schedule deferred free work, so lifetime is asynchronous.

Study notes:
- This header is the schema map for the backend: read it before `blkback.c`.
- `xen_blkif_ring` explains why request processing, grant caches, page caches, and stats are all ring-local.
- The packed request structs are the visible contract with Xen frontends; the backend code mostly translates from these into `phys_req` plus Linux bios.
