## `sources/bpf-next/drivers/block/ataflop.c`
- Purpose: Atari floppy block driver for WD1772-based hardware. It manages media probing, request dispatch, DMA, whole-track buffering, formatting, disk-change detection, and block-device registration for up to `FD_MAX_UNITS` drives.
- Important symbols/config: `atari_disk_type[]` defines supported geometries and FDC speed/stretch behavior; `minor2disktype[]` maps minors to media formats; `unit[]` tracks per-drive runtime state; module params `UseTrackbuffer` and `UserSteprate[]`; boot param `floppy=` sets `DriveType`, track buffering, and step rates.
- Dependencies: Linux block layer (`blk-mq`, `gendisk`, request helpers), timers/completions/mutex/spinlock primitives, Atari-specific DMA/FDC/PSG interfaces (`atari_stdma`, `atari_stram`, `sound_ym`, `dma_wd`, FDC IRQs). Heavily tied to hardware register semantics via `FDC_READ/FDC_WRITE`.
- Integration role: `ataflop_queue_rq()` is the blk-mq entry point; request execution flows through `do_fd_action()` into calibrate/seek/read-write/format callbacks; `fd_locked_ioctl()` exposes floppy geometry/format ioctls; init allocates DMA buffers, disks, tag sets, probes hardware, and registers `FLOPPY_MAJOR`.
- Risks: extensive global mutable state (`fd_request`, `SelectedDrive`, `Req*`, `MotorOn`, `Probing`) makes concurrency reasoning difficult; hardware timeouts and timer/IRQ interplay are fragile; media-change detection is acknowledged as unreliable for write-protected disks; track-buffered multi-sector reads have fallback/error complexity; formatting and ioctl paths share runtime state with normal I/O.
- Study notes: trace `ataflop_queue_rq() -> setup_req_params() -> do_fd_action()` first; then study `fd_rwsec_done1()` for autodetect/error policy; finally inspect `finish_fdc()` and timers to understand cleanup, dummy seek, and motor/disk-change handling.

## `sources/bpf-next/drivers/block/brd.c`
- Purpose: RAM-backed block device driver implementing in-memory disks via per-device page storage in an `xarray`.
- Important symbols/config: `struct brd_device` owns `brd_pages` and `brd_nr_pages`; module params `rd_nr`, `rd_size`, `max_part`; `brd_submit_bio()` handles reads/writes/discards; `brd_alloc()` creates gendisks with discard and NOWAIT support.
- Dependencies: block layer bio submission API, xarray page store, highmem mapping helpers (`bvec_kmap_local`), debugfs for page-count exposure, boot option `ramdisk_size=` when built-in.
- Integration role: registered on `RAMDISK_MAJOR`; supports eager device creation up to `rd_nr` and lazy on-demand instantiation via `brd_probe(dev_t)` when a device node is accessed. Debugfs exposes per-device allocated-page counts.
- Risks: sparse page allocation means reads from unwritten areas synthesize zeroes, but writes can fail under memory pressure; `REQ_NOWAIT` errors are surfaced specially; discard only frees fully page-aligned/page-covered regions; dynamic device creation relies on `max_part` normalization to avoid `dev_t` aliasing.
- Study notes: the core data path is `brd_submit_bio() -> brd_rw_bvec()`; the main storage invariant is “one xarray slot per backing page indexed by sector >> PAGE_SECTORS_SHIFT”.

## `sources/bpf-next/drivers/block/drbd/Kconfig`
- Purpose: Kconfig entry for DRBD replicated block device support and optional fault injection.
- Important symbols/config: `BLK_DEV_DRBD` is tristate and depends on `PROC_FS && INET`; it selects `LRU_CACHE` and `CRC32`. `DRBD_FAULT_INJECTION` adds runtime fault injection controls through `/sys/module/drbd/parameters/...`.
- Dependencies: networking and procfs are mandatory; authentication support is documented as requiring `CRYPTO_HMAC` plus a hash algorithm, but not auto-selected here.
- Integration role: gates compilation of the DRBD object set and optional test instrumentation.
- Risks: fault injection can simulate metadata/data read-write failures and corruption, so test-only builds can materially alter runtime behavior.
- Study notes: the help text is operationally important because it documents roles, dual-primary expectations, cluster-manager dependency, and the fault mask interface.

## `sources/bpf-next/drivers/block/drbd/Makefile`
- Purpose: Build manifest for the DRBD driver.
- Important symbols/config: `drbd-y` aggregates the core objects; `drbd-$(CONFIG_DEBUG_FS) += drbd_debugfs.o` conditionally adds debugfs support; `obj-$(CONFIG_BLK_DEV_DRBD) += drbd.o` builds the final composite module/object.
- Dependencies: `drbd_debugfs.o` is build-time gated by `CONFIG_DEBUG_FS`; the rest of the listed objects are always part of DRBD when enabled.
- Integration role: defines the link composition of the driver and shows that `drbd_actlog.c`, `drbd_bitmap.c`, `drbd_buildtag.c`, and debugfs are supporting pieces of a larger subsystem.
- Risks: none in logic here, but this file is the authoritative source for which implementation units are linked into DRBD.
- Study notes: useful for scoping research: not all DRBD behavior is in the provided files, and missing pieces like `drbd_main.o`, `drbd_req.o`, and `drbd_state.o` are central.

## `sources/bpf-next/drivers/block/drbd/drbd_actlog.c`
- Purpose: Implements DRBD activity log and resync-extent coordination, plus synchronous metadata page I/O for activity-log transactions.
- Important symbols/config: `struct al_transaction_on_disk` is the 4 KiB on-disk transaction format with big-endian fields and `crc32c`; `drbd_md_get_buffer()/put_buffer()` serialize metadata page use; `drbd_al_begin_io_*()` and `drbd_al_complete_io()` manage active-log extent admission; `drbd_rs_begin_io()/complete_io()` manage resync extent locking and throttling.
- Dependencies: internal DRBD types and LRU-cache helpers (`lc_*`), bitmap helpers from `drbd_bitmap.c`, metadata bio submission (`drbd_md_endio`, `drbd_md_io_bio_set`), state/flag helpers, wait queues and spinlocks.
- Integration role: sits between normal write I/O and metadata consistency. It ensures writes activate appropriate AL extents, persists transactions to on-disk metadata, coordinates with resync so application writes and resync do not race unsafely, and updates bitmap progress bookkeeping.
- Risks: correctness depends on tight lock ordering and refcount discipline across `al_lock`, LRU cache elements, wait queues, and `get_ldev`; several paths intentionally avoid blocking or degrade to retries (`-ENOBUFS`, `-EAGAIN`, priority bits); metadata timeouts can trigger force-detach; multi-extent requests and resync throttling logic are subtle.
- Study notes: start with `drbd_al_begin_io_prepare/commit`, then `__al_write_transaction()`, then the resync path (`drbd_rs_begin_io`, `drbd_try_rs_begin_io`, `update_sync_bits`). The key abstraction is that AL extents are smaller than resync extents, so the file constantly translates and arbitrates between the two.

## `sources/bpf-next/drivers/block/drbd/drbd_bitmap.c`
- Purpose: Manages DRBD’s in-memory and on-disk dirty/out-of-sync bitmap, including resize, bit operations, full/partial bitmap I/O, and per-page writeout tracking.
- Important symbols/config: `struct drbd_bitmap` stores bitmap pages, lock state, set-bit count, resize serialization, and page writeout hints; page-private flag bits (`BM_PAGE_IO_LOCK`, `BM_PAGE_NEED_WRITEOUT`, `BM_PAGE_LAZY_WRITEOUT`, etc.) drive async I/O policy; public APIs include `drbd_bm_resize`, `drbd_bm_read/write*`, `drbd_bm_set_bits`, `drbd_bm_clear_bits`, `drbd_bm_total_weight`, and find/test/count helpers.
- Dependencies: highmem page mapping, bio-based metadata I/O, DRBD local-disk lifetime helpers, mempools/biosets, and bitmap bit operations with explicit little-endian layout. Many functions assume metadata layout from `device->ldev->md`.
- Integration role: the bitmap is the authoritative resync/out-of-sync map used by activity-log code, resync code, and attach/resize flows. It also persists state to the metadata device and supports lazy or hinted writeout to reduce metadata traffic.
- Risks: cross-architecture bit/word/page math is complex and explicitly carries 32-bit/64-bit caveats; resizing while preserving semantics is delicate; many routines are intentionally “inherently racy” unless protected by higher-level locking; metadata page-private flags are overloaded for both indexing and I/O state; partial-page on-disk bitmap boundaries must be handled precisely.
- Study notes: understand the invariants around `bm_set`, `bm_bits`, and little-endian in-memory layout first. Then read `drbd_bm_resize()`, `bm_rw()`, and `__bm_change_bits_to()`; those three explain most of capacity management, persistence, and mutation semantics.

## `sources/bpf-next/drivers/block/drbd/drbd_buildtag.c`
- Purpose: Supplies a small runtime build-tag string for DRBD version/debug reporting.
- Important symbols/config: `drbd_buildtag()` returns a static string; when built as a module it formats `THIS_MODULE->srcversion`, otherwise it returns `"built-in"`.
- Dependencies: `linux/drbd_config.h` and `linux/module.h`.
- Integration role: consumed by user-visible diagnostics, notably debugfs version reporting.
- Risks: minimal; uses lazy initialization of a static buffer without explicit locking, but repeated identical initialization is effectively harmless here.
- Study notes: this is a utility leaf, mainly relevant when tracing version/debug output.

## `sources/bpf-next/drivers/block/drbd/drbd_debugfs.c`
- Purpose: Exposes DRBD runtime diagnostics through debugfs for resources, connections, devices, and peer devices.
- Important symbols/config: root directories `drbd`, `resources`, `minors`; `in_flight_summary`, `callback_history`, `oldest_requests`, `act_log_extents`, `resync_extents`, `data_gen_id`, and `ed_gen_id` files; `drbd_single_open()` safely pins objects with `kref_get_unless_zero()` before opening seq files.
- Dependencies: debugfs, seq_file, DRBD internal structures (`drbd_request`, timing details, resource/device/connection lists), socket internals (`tcp_sock`) for buffer stats, and LRU-cache dump helpers.
- Integration role: strictly observability. It turns internal request state, metadata I/O activity, bitmap I/O, AL/resync cache state, callback history, and generation IDs into operator-readable debugfs views.
- Risks: many snapshots are intentionally racy and approximate; outputs depend on internal structure stability; direct inspection of socket queue counters and unlocked copied structs (`md_io`, timing details) can show transient inconsistencies, though code documents this.
- Study notes: `in_flight_summary_show()` is the highest-value overview because it aggregates pending bitmap I/O, metadata I/O, peer requests, AL waiters, and transfer-log summaries. The file also demonstrates DRBD’s kref/debugfs lifetime discipline.

## `sources/bpf-next/drivers/block/drbd/drbd_debugfs.h`
- Purpose: Debugfs interface header for DRBD, with real declarations under `CONFIG_DEBUG_FS` and no-op inline stubs otherwise.
- Important symbols/config: init/cleanup functions and add/cleanup hooks for `resource`, `connection`, `device`, and `peer_device`.
- Dependencies: `debugfs.h`, `drbd_int.h`, and `CONFIG_DEBUG_FS`.
- Integration role: allows the rest of DRBD to call debugfs hooks unconditionally while compiling out implementation when debugfs is disabled.
- Risks: minimal; the main significance is API shape and compile-time feature gating.
- Study notes: useful for identifying debugfs touchpoints and understanding that debug instrumentation is optional and designed to disappear cleanly from non-debugfs builds.
