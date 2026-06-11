## `sources/bpf-next/drivers/block/xen-blkback/xenbus.c`
Purpose: Xen blkback xenbus-side backend lifecycle for a virtual block device: probe/remove, xenstore negotiation, ring setup/teardown, sysfs stats, and block-device exposure. Important symbols: `backend_info`, `xen_blkif_alloc()/free()/disconnect()`, `connect_ring()`, `read_per_ring_refs()`, `backend_changed()`, `frontend_changed()`, `connect()`, plus module params `feature_persistent` and `buffer_squeeze_duration_ms`. Dependencies/integration: heavy use of Xenbus, grant table/event-channel APIs, kernel kthreads, block-device helpers (`bdev_file_open_by_dev`, cache/discard capability queries), and internal blkback types from `common.h`; it bridges hotplug/xenstore state into live backend worker threads (`xen_blkif_schedule`) per ring.

Risks/study notes: state handling is subtle because frontend/backend watches can race; `xen_update_blkif_status()` only connects once ring IRQs and `vbd.bdev_file` are ready. Ring setup validates protocol, queue count, ring-page-order, and allocates per-request metadata before mapping grants; disconnect must unwind partially initialized rings and returns `-EBUSY` when I/O is still inflight. Pay attention to persistent grant cleanup invariants (`BUG_ON` checks), deferred freeing via workqueue/module refcounting, and the xenstore ABI fields written/read (`feature-*`, `ring-ref*`, `event-channel`, `multi-queue-*`, `sector-size`, `physical-sector-size`).

## `sources/bpf-next/drivers/block/xen-blkfront.c`
Purpose: Xen paravirtual block frontend driver implementing blk-mq request submission, grant management, xenbus negotiation, suspend/resume recovery, and gendisk registration for `/dev/xvd*`. Important symbols: `blkfront_info`, `blkfront_ring_info`, `blk_shadow`, `blkif_queue_rw_req()/discard_req()`, `blkif_completion()`, `talk_to_blkback()`, `blkfront_connect()`, `blkfront_resume()`, and module params `max_indirect_segments`, `max_queues`, `max_ring_page_order`, `trusted`, `feature_persistent`. Dependencies/integration: uses Xen ring/grant/event APIs, blk-mq, gendisk minor allocation, xenbus frontend state machine, and backend-advertised features (`feature-barrier`, `feature-flush-cache`, `feature-discard`, `feature-persistent`, `feature-max-indirect-segments`).

Risks/study notes: the core complexity is request-to-grant translation and response recovery, especially for indirect descriptors and the fallback “extra request” split path when indirect support is absent. Persistent grants and bounce buffering interact tightly: trusted-backend decisions affect `bounce`, completion has to detect still-mapped grants, and delayed work periodically purges persistent grants. Suspend/resume is nontrivial: outstanding bios/requests are harvested, rings rebuilt, backend features re-read, and blk-mq queue counts updated; study `blkif_free_ring()`, `blkif_recover()`, and `blkif_interrupt()` together.

## `sources/bpf-next/drivers/block/z2ram.c`
Purpose: Amiga-specific RAM-disk block driver exposing Zorro II RAM, Chip RAM, or selected memory-list entries as block devices under major `Z2RAM_MAJOR`. Important symbols: global `z2ram_map` translation table, `z2_open()` lazy backing-memory acquisition, `z2_queue_rq()` direct memcpy I/O, helper collectors `get_z2ram()`/`get_chipram()`, and `z2ram_register_disk()`. Dependencies/integration: tied to Amiga/m68k platform helpers (`zorro_unused_z2ram`, `amiga_chip_alloc/free`, `m68k_memory`, `z_remap_nocache_nonser`), blk-mq single-queue setup, and gendisk registration for eight minors representing different memory sources.

Risks/study notes: only one backing selection can be active at a time (`current_device`), enforced at open time with a global mutex, so multi-device concurrency is intentionally restricted. I/O path uses `bio_data(req->bio)` and `blk_rq_cur_bytes()` rather than iterating all segments, so the visible code assumes very simple request layout; that is a point worth validating against surrounding block-layer expectations. Cleanup is incomplete for remapped memory (`z2_release()` says `FIXME: unmap memory`), so lifetime and mapping correctness are the main areas to scrutinize.

## `sources/bpf-next/drivers/block/zloop.c`
Purpose: zoned loopback block driver that models each zone as one backing file, with a misc control device for `add`/`remove` operations and full zone-management semantics. Important symbols: `zloop_options`, `zloop_device`, `zloop_zone`, `zloop_cmd`, zone-state helpers (`zloop_do_open_zone`, `zloop_mark_full/empty`, `zloop_update_seq_zone`), async I/O path (`zloop_do_rw`, `zloop_rw`, `zloop_queue_rq`, `zloop_complete_rq`), and control path (`zloop_parse_options`, `zloop_ctl_add/remove`, `zloop_ctl_write`). Dependencies/integration: uses blk-mq zoned features, VFS file operations/truncate/xattr/stat APIs, workqueues for request execution, IDR for device IDs, and miscdevice control plane `/dev/zloop-control`.

Risks/study notes: correctness depends on zone condition/write-pointer bookkeeping across failures; sequential-zone writes mark `ZLOOP_ZONE_SEQ_ERROR` and later repair state from file size. Ordered zone append is implemented by pre-reserving the write pointer in `zloop_queue_rq()`, while normal append/write advances it later under locks; read the `wp_lock` and `open_zones_lock` ordering comments carefully. Device restore/discard-write-cache support relies on per-file `user.zloop.wp` xattrs and directory/file naming conventions (`cnv-%06u`, `seq-%06u`), so this file effectively defines the on-disk ABI for recreated devices.

## `sources/bpf-next/drivers/block/zram/Kconfig`
Purpose: Kconfig surface for zram and optional compression/writeback/tracking features. Important configuration: `CONFIG_ZRAM` selects `ZSMALLOC`; backend booleans gate compressor objects; `ZRAM_DEF_COMP_*` choice feeds the synthesized string symbol `ZRAM_DEF_COMP`; optional features include `ZRAM_WRITEBACK`, `ZRAM_TRACK_ENTRY_ACTIME`, `ZRAM_MEMORY_TRACKING`, and `ZRAM_MULTI_COMP`. Dependencies/integration: ties compressor backends to kernel library configs (`LZO`, `LZ4`, `ZSTD`, `ZLIB`, `842`) and expresses when debugfs or writeback-related tracking is required.

Risks/study notes: `ZRAM_BACKEND_FORCE_LZO` ensures at least one backend exists when no alternatives are selected, which matters because `zcomp.c` expects a nonempty backend array. The default-compressor choice is compile-time policy, not runtime discovery. `ZRAM_MEMORY_TRACKING` implicitly selects access-time tracking, so feature cost is layered.

## `sources/bpf-next/drivers/block/zram/Makefile`
Purpose: object composition for the zram module. Important configuration: always builds `zcomp.o` and `zram_drv.o` into `zram-y`, and conditionally adds backend objects keyed by the backend config symbols from Kconfig. Integration role: this Makefile is the build bridge between Kconfig feature selection and the backend registry compiled into `zcomp.c`.

Risks/study notes: the compiled backend set must stay consistent with `backends[]` guards in `zcomp.c`; adding a new backend requires touching both places. `obj-$(CONFIG_ZRAM) += zram.o` means all selected pieces fold into one module/built-in object, not separate backend modules.

## `sources/bpf-next/drivers/block/zram/backend_842.c`
Purpose: zcomp backend adapter for IBM 842 compression using the kernel `sw842` implementation. Important symbols: `create_842()` allocates `SW842_MEM_COMPRESS` workspace, `compress_842()`/`decompress_842()` call `sw842_compress()` and `sw842_decompress()`, and `backend_842` exposes the `zcomp_ops` vtable. Dependencies/integration: no parameter tuning beyond the generic `zcomp_params`; integrates through `zcomp.c` backend lookup by the name `"842"`.

Risks/study notes: setup/release hooks are no-ops, so there is no backend-private shared parameter state. Compression updates `req->dst_len` only on success; decompression ignores the returned output length beyond API validation, assuming zram always knows the target page size.

## `sources/bpf-next/drivers/block/zram/backend_842.h`
Purpose: header exporting the 842 backend descriptor to the zcomp frontend. Important symbol: `extern const struct zcomp_ops backend_842;`. Integration role: included by `zcomp.c` so the backend can appear in the compiled registry.

Risks/study notes: no local configuration or helper API; any ABI change is really in `zcomp_ops` from `zcomp.h`.

## `sources/bpf-next/drivers/block/zram/backend_deflate.c`
Purpose: zcomp backend for zlib/deflate with both compression and decompression streams per execution context. Important symbols: `struct deflate_ctx`, default tuning constants `DEFLATE_DEF_WINBITS` and `DEFLATE_DEF_MEMLEVEL`, parameter normalization in `deflate_setup_params()`, context lifecycle in `deflate_create()/destroy()`, and `backend_deflate` named `"deflate"`. Dependencies/integration: uses `zlib_deflate*`/`zlib_inflate*` APIs and per-context vmalloc’d workspaces sized from zlib helpers.

Risks/study notes: parameter defaults are applied lazily through `zcomp_params`; `level` and `winbits` matter to both workspace sizing and stream init. Error paths collapse backend/library-specific failures to `-EINVAL`, so callers do not get detailed cause information. The backend keeps separate persistent zlib state objects and resets them per request rather than reinitializing them.

## `sources/bpf-next/drivers/block/zram/backend_deflate.h`
Purpose: header declaring the deflate backend for zcomp registry use. Important symbol: `backend_deflate`. Integration role: consumed by `zcomp.c`; otherwise just couples this backend to the shared `zcomp.h` interface.

Risks/study notes: trivial wrapper; changes only matter if the backend name or ops signature changes.

## `sources/bpf-next/drivers/block/zram/backend_lz4.c`
Purpose: zcomp backend for LZ4, with optional dictionary support. Important symbols: `struct lz4_ctx` with either raw workspace (`mem`) or stream objects (`dstrm`, `cstrm`), `lz4_setup_params()` which loads a dictionary stream into `params->drv_data`, and `lz4_compress()/decompress()` choosing plain vs “continue” APIs based on dictionary presence. Dependencies/integration: depends on kernel LZ4 APIs and the generic `zcomp_params` fields `level`, `dict`, `dict_sz`, `drv_data`.

Risks/study notes: parameter release must free the dictionary stream cached in `drv_data`; context creation mirrors that by allocating different state for dict and non-dict modes. Compression copies the prepared dictionary stream into `cstrm` before each request, so shared params stay immutable while per-context state is mutable. The file lacks an SPDX line in the visible snippet, unlike neighboring backends.

## `sources/bpf-next/drivers/block/zram/backend_lz4.h`
Purpose: header exporting the LZ4 backend descriptor. Important symbol: `backend_lz4`. Integration role: allows `zcomp.c` to include and register the backend.

Risks/study notes: no standalone behavior; all semantics live in `backend_lz4.c` and `zcomp.h`.

## `sources/bpf-next/drivers/block/zram/backend_lz4hc.c`
Purpose: zcomp backend for high-compression LZ4HC, again with optional dictionary support. Important symbols: `struct lz4hc_ctx`, `lz4hc_setup_params()` defaulting `level` to `LZ4HC_DEFAULT_CLEVEL`, context lifecycle split between raw workspace vs stream objects, and `lz4hc_compress()/decompress()` using HC-specific APIs. Dependencies/integration: kernel LZ4HC APIs plus `zcomp_params` dictionary and level fields; registered as `"lz4hc"`.

Risks/study notes: unlike plain LZ4, release params is a no-op because no shared prepared dictionary object is stored in `drv_data`; dictionary state is rebuilt into the per-context compressor stream per request. Error handling normalizes many library failures to `-EINVAL`. Creation error returns `-EINVAL` rather than `-ENOMEM`, even for allocation-triggered cleanup paths.

## `sources/bpf-next/drivers/block/zram/backend_lz4hc.h`
Purpose: header declaring the LZ4HC backend descriptor. Important symbol: `backend_lz4hc`. Integration role: registry glue for `zcomp.c`.

Risks/study notes: effectively a thin forward declaration.

## `sources/bpf-next/drivers/block/zram/backend_lzo.c`
Purpose: zcomp backend for classic LZO compression. Important symbols: `lzo_create()` allocates `LZO1X_MEM_COMPRESS` workspace, `lzo_compress()` uses `lzo1x_1_compress`, `lzo_decompress()` uses `lzo1x_decompress_safe`, and `backend_lzo` is named `"lzo"`. Dependencies/integration: relies on kernel LZO library and uses no extra backend parameters or shared driver data.

Risks/study notes: setup/release hooks are no-ops, so this is one of the simplest backends. It returns raw LZO error codes for failures rather than mapping them to `-EINVAL`, unlike several other backends.

## `sources/bpf-next/drivers/block/zram/backend_lzo.h`
Purpose: header exporting the LZO backend descriptor. Important symbol: `backend_lzo`. Integration role: included by `zcomp.c` for registry construction.

Risks/study notes: no independent logic.

## `sources/bpf-next/drivers/block/zram/backend_lzorle.c`
Purpose: zcomp backend for LZO-RLE, which is also the default compressor in Kconfig unless reconfigured. Important symbols: `lzorle_create()/destroy()` mirror LZO workspace handling, `lzorle_compress()` calls `lzorle1x_1_compress`, `lzorle_decompress()` falls back to `lzo1x_decompress_safe`, and `backend_lzorle` is named `"lzo-rle"`. Dependencies/integration: same LZO library family as plain LZO, surfaced through the common `zcomp_ops`.

Risks/study notes: behavior is intentionally parallel to `backend_lzo.c`, making it a good baseline when comparing backend adapters. Like LZO, it passes through library status codes directly.

## `sources/bpf-next/drivers/block/zram/backend_lzorle.h`
Purpose: header declaring the LZO-RLE backend descriptor. Important symbol: `backend_lzorle`. Integration role: registry include for `zcomp.c`.

Risks/study notes: no local behavior beyond API exposure.

## `sources/bpf-next/drivers/block/zram/backend_zstd.c`
Purpose: zcomp backend for Zstandard, including optional dictionary-based compression/decompression with custom allocators. Important symbols: `struct zstd_ctx`, `struct zstd_params`, custom alloc/free hooks, `zstd_setup_params()` building `cdict`/`ddict` and cached compression parameters, `zstd_create()` choosing embedded workspaces vs advanced contexts, and `backend_zstd` named `"zstd"`. Dependencies/integration: depends on kernel zstd APIs and uses `params->drv_data` heavily to store backend-private immutable shared state.

Risks/study notes: creation path is more complex than other backends because it supports two execution models; note the special cleanup comments around `cctx_mem`/`dctx_mem` versus separately allocated contexts. `zstd_create()` calls `zstd_release_params(params)` on error before `zstd_destroy()`, so parameter lifetime must remain carefully paired with `zcomp_destroy()`. As in other backends, many failures are flattened to `-EINVAL`, hiding exact zstd status.

## `sources/bpf-next/drivers/block/zram/backend_zstd.h`
Purpose: header exporting the Zstd backend descriptor. Important symbol: `backend_zstd`. Integration role: makes the backend visible to the frontend registry.

Risks/study notes: trivial declaration-only file.

## `sources/bpf-next/drivers/block/zram/zcomp.c`
Purpose: shared zram compression frontend that registers available backends, manages per-CPU compression streams, and exposes a backend-agnostic API for compress/decompress operations. Important symbols: static `backends[]` registry compiled from Kconfig, `zcomp_strm_init()/free()`, `lookup_backend_ops()`, `zcomp_stream_get()/put()`, `zcomp_compress()/decompress()`, CPU hotplug hooks `zcomp_cpu_up_prepare()`/`zcomp_cpu_dead()`, and public constructors `zcomp_create()/destroy()`. Dependencies/integration: depends on every enabled backend header, sysfs string matching for backend names, per-CPU allocation, and CPU hotplug state `CPUHP_ZCOMP_PREPARE`.

Risks/study notes: concurrency is centered on one mutexed stream per CPU; `zcomp_stream_get()` explicitly handles migration races where a CPU’s stream may have been freed between `raw_cpu_ptr()` and locking. `zcomp_init()` calls backend `setup_params()` once per compressor instance, so `zcomp_params` is immutable shared state while request-time scratch state stays per CPU. The code assumes at least one backend is compiled and enforces that with `BUILD_BUG_ON(ARRAY_SIZE(backends) <= 1)`.

## `sources/bpf-next/drivers/block/zram/zcomp.h`
Purpose: interface contract between zram’s generic compression layer and backend implementations. Important symbols: `struct zcomp_params` for immutable per-compressor tuning/shared driver data, `struct zcomp_ctx` and `struct zcomp_strm` for mutable per-CPU execution state, `struct zcomp_req` request envelope, `struct zcomp_ops` backend vtable, and the public API declarations for stream acquisition and compression. Dependencies/integration: includes only `linux/mutex.h`, keeping the ABI surface minimal for backend files and `zcomp.c`.

Risks/study notes: the header encodes the key separation of lifetimes: shared params versus per-context scratch state. Backend authors must honor that split, especially if storing prepared dictionaries in `drv_data`. `ZCOMP_PARAM_NOT_SET` is the sentinel every backend uses to apply defaults lazily.
