## `sources/bpf-next/drivers/block/null_blk/zoned.c`
- Purpose: implements zoned-device behavior for `null_blk`, including zone layout creation, zone reporting, write/append rules, zone management ops, and configfs-driven fault/state injection.
- Important symbols: `null_init_zoned_dev()` validates `zone_size`/`zone_capacity`, allocates `dev->zones`, initializes conventional vs sequential zones, and programs `queue_limits` (`BLK_FEAT_ZONED`, `chunk_sectors`, append/open/active limits). `null_process_zoned_cmd()` is the main dispatch for zoned I/O and management ops. `null_zone_write()` enforces write-pointer semantics and zone-append behavior.
- Dependencies/configuration: relies on `null_blk.h` types/helpers plus block-layer zone enums/status codes; uses `trace_nullb_*` tracepoints from `trace.h`; lock type switches between `spinlock` and `mutex` based on `dev->memory_backed`.
- Integration role: this is the zoned backend for the null block driver, translating user-configured geometry/limits into per-zone state and feeding the block layer through report/revalidate callbacks and queue limits.
- Risks: dual-locking model means callers must respect whether zone state is protected by IRQ-safe spinlocks or mutexes; resource counters (`nr_zones_*`) and `zone_res_lock` must stay consistent across state transitions; `NULL_ZONE_INVALID_WP` is used for read-only/offline zones, so write/append paths depend on strict sentinel handling.
- Study notes: follow the state machines around `null_check_zone_resources()`, `null_open_zone()/close_zone()/finish_zone()/reset_zone()`, and `null_set_zone_cond()`; note that `null_report_zones()` copies zone state into a local `blk_zone` specifically to avoid stacked-driver mutation of the backing array.

## `sources/bpf-next/drivers/block/ps3disk.c`
- Purpose: PS3 disk block driver that exposes PS3 storage regions as Linux block devices using LV1 hypervisor storage calls.
- Important symbols: `struct ps3disk_private` holds the queue lock, blk-mq tag set, single in-flight request pointer, geometry info, and ATA model/capacity. `ps3disk_submit_request_sg()` uses a bounce buffer plus `lv1_storage_read()/write()`. `ps3disk_identify()` issues an ATA IDENTIFY command and parses capacity/model.
- Dependencies/configuration: depends on PS3 firmware/HV interfaces (`lv1call.h`, `ps3stor.h`, `firmware.h`), blk-mq, and ATA helpers. Queue limits are derived from `dev->blk_size` and fixed `BOUNCE_SIZE` (`64 KiB`).
- Integration role: registered as a `ps3_system_bus_driver` for `PS3_MATCH_ID_STOR_DISK`; probe allocates the bounce buffer, sets up PS3 storage interrupt handling, creates a single-queue blk-mq disk, and publishes it under names like `ps3da`.
- Risks: request handling is effectively single outstanding I/O via `priv->req`; interrupt completion assumes the stored request is authoritative. `ps3disk_identify(dev)` is called without checking its return value, so probe can continue with missing model/raw-capacity metadata. All data transfers are capped by the bounce buffer and block-size alignment constraints.
- Study notes: the main flow is `ps3disk_queue_rq()` -> `ps3disk_do_request()` -> async LV1 request -> `ps3disk_interrupt()` completion. The scatter/gather helpers only marshal between bios and the bounce buffer; actual DMA is hypervisor-managed.

## `sources/bpf-next/drivers/block/ps3vram.c`
- Purpose: exposes a chunk of PS3 GPU video RAM as a block device, using RSX DMA transfers between XDR memory and VRAM plus a software cache.
- Important symbols: `struct ps3vram_priv` owns GPU memory/context handles, mapped control/report regions, FIFO ring pointers, cache metadata, and a serialized bio list. `ps3vram_upload()/download()` build RSX DMA commands. `ps3vram_cache_match()/load()/evict()/flush()` implement a fully associative cache over VRAM pages.
- Dependencies/configuration: tightly coupled to PS3 GPU/HV APIs (`lv1_gpu_*`, `ps3gpu.h`) and hard-coded memory layout constants (`XDR_BUF_SIZE`, FIFO offsets, cache page sizes). Module parameter `size` controls requested VRAM allocation, aligned to MiB.
- Integration role: probe opens the GPU HV device, allocates VRAM/context/XDR mappings, binds DMA channels, initializes the cache, and registers a no-partition block disk named `ps3vram`. I/O enters through `submit_bio` and is processed synchronously one bio at a time.
- Risks: cache replacement is random (`jiffies + counter`) rather than LRU, so locality-sensitive workloads may behave poorly; bio processing is serialized via `bio_list`, limiting concurrency; notifier/ring waits can time out and leave the driver dependent on cleanup/error paths. `/proc/ps3vram` is global and exposes only cache hit/miss counters.
- Study notes: the critical path is `ps3vram_submit_bio()` -> `ps3vram_do_bio()` -> `ps3vram_read()/write()` -> cache lookup -> DMA upload/download on eviction/load. Watch the distinction between cached XDR offsets and VRAM addresses.

## `sources/bpf-next/drivers/block/rbd.c`
- Purpose: Ceph RADOS Block Device driver, mapping Ceph images to Linux block devices with support for format 1/2 metadata, snapshots, layering, exclusive locks, object maps, copy-up, and sysfs-managed map/unmap.
- Important symbols: `struct rbd_device` is the central runtime object (disk, Ceph client/spec, header/layout, watch/lock state, object map, parent chain, blk-mq tag set). Request execution is split across `struct rbd_img_request` and `struct rbd_obj_request`, with explicit read/write/copyup state machines (`rbd_img_advance()`, `rbd_obj_advance_read()`, `rbd_obj_advance_write()`).
- Dependencies/configuration: depends heavily on libceph/osd/mon/cls-lock interfaces and `rbd_types.h` constants. Sysfs bus attributes `add`, `remove`, `add_single_major`, `remove_single_major`, and `supported_features` are the visible control plane. Module param `single_major` changes device-numbering strategy.
- Integration role: initialization sets up slab caches, a global workqueue, optional shared major allocation, and the `rbd` sysfs bus. Mapping flow is `do_rbd_add()` -> parse args/options -> acquire/share Ceph client -> probe image header/layout/features -> optionally acquire exclusive lock/watch/object map -> create blk-mq disk -> publish device and sysfs node.
- Request-path notes: `rbd_queue_rq()` classifies block ops into read/write/discard/zeroout, `rbd_queue_workfn()` maps file extents to object extents, and object requests are sent as Ceph OSD ops. Layered writes may trigger parent reads plus copy-up; object-map updates are issued before/after destructive writes.
- Locking/watch notes: exclusive-lock handling is elaborate and distributed across watch callbacks, delayed work, and `lock_rwsem`; `rbd_request_lock()`, `rbd_try_lock()`, `rbd_release_lock()`, and re-registration paths coordinate ownership and failover. `header_rwsem` protects mutable image metadata, while `object_map_lock` protects the in-memory bitpacked object map.
- Risks: this file is concurrency-dense, with overlapping use of `spinlock`, `mutex`, `rwsem`, completions, workqueues, and per-request pending counters; the copy-up/object-map/lock-owner interactions are the highest-risk logic. Error handling often has to unwind partially initialized watch/lock/parent/object-map state, so resource ordering matters.
- Study notes: a good reading order is `do_rbd_add()`/`rbd_dev_image_probe()` for setup, `rbd_queue_rq()`/`rbd_queue_workfn()` for I/O entry, then the object/image state machines, and finally the watch/lock code. `rbd_types.h` is required context for object names, notify ops, object-map states, and on-disk header layout.

## `sources/bpf-next/drivers/block/rbd_types.h`
- Purpose: shared constants and on-disk type definitions for the RBD driver, covering format-1/format-2 naming, locking, notify op codes, object-map states, and v1 header layout.
- Important symbols: `RBD_HEADER_PREFIX`, `RBD_OBJECT_MAP_PREFIX`, `RBD_ID_PREFIX`, `RBD_V1_DATA_FORMAT`, `RBD_V2_DATA_FORMAT`; lock identifiers `RBD_LOCK_NAME`, `RBD_LOCK_TAG`, `RBD_LOCK_COOKIE_PREFIX`; notify enum `rbd_notify_op`; object-map states `OBJECT_NONEXISTENT`, `OBJECT_EXISTS`, `OBJECT_PENDING`, `OBJECT_EXISTS_CLEAN`.
- ABI/on-disk relevance: `struct rbd_image_header_ondisk` and `struct rbd_image_snap_ondisk` describe the packed v1 metadata format that `rbd.c` validates and decodes directly. Header text/signature/version constants are part of that compatibility contract.
- Integration role: `rbd.c` uses these definitions for naming Ceph objects, interpreting object-map flags, decoding notifications, and parsing legacy headers. The file is small but central to metadata interoperability.
- Risks: packed structs and fixed string constants are wire/on-disk sensitive; any mismatch would break legacy image discovery. The object-map state values are also protocol-level assumptions shared with Ceph object-class methods.
- Study notes: read this before `rbd.c` if you need to understand why header/object names look different between image format 1 and 2.

## `sources/bpf-next/drivers/block/rnbd/Kconfig`
- Purpose: Kconfig definitions for the RDMA Network Block Device client/server components.
- Important symbols/configuration: `BLK_DEV_RNBD` is a hidden bool selected by either side. `BLK_DEV_RNBD_CLIENT` depends on `INFINIBAND_RTRS_CLIENT` and selects `SG_POOL`. `BLK_DEV_RNBD_SERVER` depends on `INFINIBAND_RTRS_SERVER`.
- Integration role: establishes build-time feature gates for RNBD over RTRS/RDMA; client and server can be built independently as modules or built-ins.
- Risks: the hidden umbrella symbol means other code may key off `CONFIG_BLK_DEV_RNBD` even when only one side is enabled. No defaults are provided, so enablement is entirely dependency- and config-driven.
- Study notes: the help text makes clear this driver sits on RTRS rather than generic TCP/NBD plumbing.

## `sources/bpf-next/drivers/block/rnbd/Makefile`
- Purpose: build rules for RNBD client/server objects.
- Important symbols/configuration: adds include path `-I$(srctree)/drivers/infiniband/ulp/rtrs`; client composite object is `rnbd-client-y := rnbd-clt.o rnbd-clt-sysfs.o`; server composite object is `rnbd-server-y := rnbd-srv.o rnbd-srv-sysfs.o rnbd-srv-trace.o`.
- Dependencies: `CFLAGS_rnbd-srv-trace.o = -I$(src)` suggests locally generated or local-header trace definitions for the server trace unit.
- Integration role: ties `CONFIG_BLK_DEV_RNBD_CLIENT` and `CONFIG_BLK_DEV_RNBD_SERVER` to separately linked module objects, matching the Kconfig split.
- Risks: include-path coupling to the RTRS tree means RNBD sources expect RTRS internal headers/layout, not just exported interfaces. The server trace object has a special include requirement that may matter for trace header generation.
- Study notes: this Makefile confirms there are separate sysfs frontends for client and server and only the server currently has an explicit trace compilation unit.
