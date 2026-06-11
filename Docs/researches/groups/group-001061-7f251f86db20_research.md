## `sources/bpf-next/drivers/block/drbd/drbd_int.h`
Purpose: central internal DRBD header defining the core object model, protocol-facing helpers, bitmap/meta-data layout constants, concurrency primitives, and cross-module function declarations. It is the shared contract tying request processing, networking, resync, bitmap IO, state management, metadata persistence, and admin/control paths together.

- Important types:
  - `struct drbd_resource`: top-level replication group; owns `connections`, `devices`, config mutexes, `req_lock`, suspension flags, and CPU affinity mask.
  - `struct drbd_connection`: peer link state; owns sockets, negotiated protocol/features, transfer log, crypto transforms, worker/receiver threads, and sender workqueue.
  - `struct drbd_device`: per-volume state; owns backing device, virtual disk, timers, bitmap/resync state, request interval trees, counters, and deferred submit worker.
  - `struct drbd_peer_device`: per-connection/per-volume attachment used to route volume traffic over a specific connection.
  - `struct drbd_request` and `struct drbd_peer_request`: local and peer-side IO tracking objects, both embedding `struct drbd_work` / `struct drbd_interval`.
  - `struct drbd_md` / `struct drbd_backing_dev`: in-core metadata layout and backing/meta block devices.
  - `struct drbd_thread`, `struct drbd_work_queue`, `struct bm_xfer_ctx`, `struct bm_io_work`, `struct drbd_bm_aio_ctx`: thread/work/bitmap plumbing.
- Important symbols/configuration:
  - Fault injection: `DRBD_FAULT_*`, `drbd_insert_fault()`, gated by `CONFIG_DRBD_FAULT_INJECTION`.
  - Device/connection flags encode most lifecycle and error handling: e.g. `MD_DIRTY`, `BITMAP_IO`, `FORCE_DETACH`, `NET_CONGESTED`, `SEND_PING`, `DEVICE_WORK_PENDING`.
  - Bitmap/meta-data geometry is hard-coded here: `BM_BLOCK_SHIFT=12`, `BM_EXT_SHIFT=24`, `AL_EXTENT_SHIFT=22`, `DRBD_MAX_BIO_SIZE`, fixed/flexible metadata sector limits.
  - Inline helpers enforce protocol and lifetime rules: `get_ldev()/put_ldev()`, `inc_ap_bio()/dec_ap_bio()`, `drbd_state_is_stable()`, `drbd_chk_io_error_()`, `drbd_md_first_sector()/last_sector()/ss()`, `drbd_device_post_work()`.
- Dependencies:
  - Pulls in Linux block, socket, crypto, RCU/IDR/list/rbtree infrastructure and DRBD public/generated APIs.
  - Depends on local headers `drbd_state.h`, `drbd_protocol.h`, `drbd_interval.h`, string/printk helpers.
  - Declares APIs implemented across `drbd_main.c`, `drbd_worker.c`, `drbd_receiver.c`, `drbd_actlog.c`, `drbd_nl.c`, bitmap code, proc/debug paths.
- Integration role:
  - This header is the backbone of the driver. Most `.c` files can manipulate shared state only because layout, flags, counters, and locking/lifetime conventions are standardized here.
  - The embedded interval trees in requests connect this header directly to `drbd_interval.[ch]`.
- Risks:
  - Heavy reliance on lock discipline and bitflag state machines; misuse of `req_lock`, `uuid_lock`, RCU, or `local_cnt`/`ap_bio_cnt` refs can cause subtle corruption or teardown races.
  - Many invariants are architectural: sector/bitmap alignment, protocol-version gates, fixed packet size limits, and metadata layout assumptions.
  - `first_peer_device(device)` is used widely and implicitly assumes presence of at least one peer-device in many paths.
- Study notes:
  - Read this as the map before reading implementation files.
  - Track the major lifetimes: resource -> connection -> peer_device/device; local disk refs via `get_ldev`; request completion via `completion_ref` and `kref`.
  - The inline helpers near the bottom contain critical behavior, not just convenience wrappers.

## `sources/bpf-next/drivers/block/drbd/drbd_interval.c`
Purpose: augmented rbtree implementation for sector intervals used to detect overlapping IO and track pending local/peer requests efficiently.

- Important symbols:
  - `struct drbd_interval` fields are interpreted here as `[sector, sector + size/512)`.
  - `RB_DECLARE_CALLBACKS_MAX(..., end, NODE_END)` maintains subtree max-end augmentation.
  - `drbd_insert_interval()`: inserts while updating cached `end`; breaks ties on pointer address when sectors match.
  - `drbd_contains_interval()`: safe membership test that does not dereference `interval` until it is proven to be the exact tree node.
  - `drbd_remove_interval()`: skips empty nodes to avoid repeated removal.
  - `drbd_find_overlap()` / `drbd_next_overlap()`: find first and subsequent overlaps in sorted order.
- Dependencies:
  - Uses `linux/rbtree_augmented.h` and the `drbd_interval` layout from `drbd_interval.h`.
  - Depends on sector size granularity being 512-byte aligned; enforced with `BUG_ON(!IS_ALIGNED(size, 512))`.
- Integration role:
  - Backing data structure for `drbd_device.read_requests` and `drbd_device.write_requests` declared in `drbd_int.h`.
  - Supports conflict detection / waiting logic for request coordination and activity-log handling elsewhere in DRBD.
- Risks:
  - Pointer-address tie-breaking means the tree ordering is stable only for live objects; callers must not assume uniqueness by sector alone.
  - `BUG_ON` turns misaligned sizes into kernel crashes, so callers must sanitize request sizes first.
  - Removal relies on `RB_EMPTY_NODE` state; double-remove bugs would otherwise corrupt the tree.
- Study notes:
  - The key optimization is the augmented `end` field: left subtree pruning in `drbd_find_overlap()` avoids full scans.
  - `drbd_next_overlap()` assumes overlapping nodes reachable via `rb_next()` remain ordered by sector; this matches the insertion ordering.

## `sources/bpf-next/drivers/block/drbd/drbd_interval.h`
Purpose: public internal definition of DRBD interval nodes and small helpers/macros for overlap traversal.

- Important symbols:
  - `struct drbd_interval`:
    - `rb`: rbtree node linkage.
    - `sector`, `size`: request span.
    - `end`: augmented max-end cache for subtree.
    - bitfields `local`, `waiting`, `completed`: request classification and wakeup/conflict state.
    - `partially_in_al_next_enr`: continuation marker for partially successful nonblocking activity-log admission.
  - `drbd_clear_interval()` and `drbd_interval_empty()` wrap rbtree node state helpers.
  - APIs exported to users: `drbd_insert_interval`, `drbd_contains_interval`, `drbd_remove_interval`, `drbd_find_overlap`, `drbd_next_overlap`.
  - `drbd_for_each_overlap` macro provides iteration over all overlaps for a given range.
- Dependencies:
  - Linux `types.h` and `rbtree.h`.
  - Implemented by `drbd_interval.c`; embedded into request structs declared in `drbd_int.h`.
- Integration role:
  - Establishes a reusable interval abstraction shared by local requests and peer requests.
  - Its bitfields are part of higher-level waiting/progress semantics, especially `waiting` and `completed`.
- Risks:
  - `size` is in bytes while `sector`/`end` are in sectors; code mixing units incorrectly will break overlap detection.
  - The header itself does not enforce alignment or lifetime rules; those are assumed by callers and implementation.
- Study notes:
  - This file is small but important because request conflict behavior depends on these exact units and flags.
  - Read together with `drbd_interval.c`; the API meaning is clearer there than from prototypes alone.

## `sources/bpf-next/drivers/block/drbd/drbd_main.c`
Purpose: main DRBD core implementation for module init/exit, device/resource/connection lifecycle, thread startup/shutdown, socket/protocol framing, packet send paths, metadata read/write, bitmap transfer, transfer-log handling, and several utility control flows.

- Important areas and symbols:
  - Module/global setup:
    - Module params: `minor_count`, `usermode_helper`, `proc_details`, `allow_oos`, `disable_sendpage`, and optional fault injection knobs.
    - Globals exported in `drbd_int.h`: `drbd_devices`, `drbd_resources`, mempools, biosets, `drbd_ratelimit_state`.
  - Lifecycle:
    - `drbd_init()` / `drbd_cleanup()` register block major, netlink family, proc/debugfs, mempools, retry workqueue.
    - `drbd_create_resource()`, `conn_create()`, `drbd_create_device()`, `drbd_delete_device()`, `drbd_destroy_*()` manage the ownership graph with `kref`s and IDRs.
    - `drbd_init_set_defaults()` and `drbd_device_cleanup()` initialize/reset per-device runtime state.
  - Threads/work:
    - `drbd_thread_start()`, `_drbd_thread_stop()`, `drbd_thread_setup()` implement DRBD-managed kthreads with restart semantics.
    - `drbd_calc_cpu_mask()` / `drbd_thread_current_set_cpu()` distribute resource threads across CPUs.
    - `drbd_flush_workqueue()` injects a completion work item to drain sender work.
    - Retry path: global `retry` worker and `drbd_restart_request()` requeue postponed requests.
  - Transfer log and request coordination:
    - `tl_release()`, `_tl_restart()`, `tl_clear()`, `tl_abort_disk_io()` manipulate pending requests across disconnects and barrier ACKs.
  - Wire protocol send path:
    - `drbd_header_size()`, `prepare_header*()`, `__send_command()`, `conn_send_command()`, `drbd_send_command()` abstract protocol-version-dependent framing.
    - High-level senders include `drbd_send_protocol`, `drbd_send_sync_param`, `drbd_send_uuids`, `drbd_send_sizes`, `drbd_send_state*`, `drbd_send_ack*`, `drbd_send_dblock`, `drbd_send_block`, bitmap senders, ping senders.
    - Data path distinguishes copy send (`_drbd_send_bio`) from page-based send (`_drbd_send_zc_bio`, `_drbd_send_zc_ee`), gated by `disable_sendpage`, page safety, and protocol ack semantics.
  - Metadata:
    - `meta_data_on_disk` defines the 4 KiB superblock layout written/read on disk.
    - `drbd_md_write()`, `drbd_md_sync()`, `drbd_md_read()`, `drbd_md_mark_dirty()`, `drbd_uuid_*()` implement persistent metadata and UUID history handling.
    - `check_activity_log_stripe_size()` and `check_offsets_and_sizes()` validate on-disk layout invariants.
  - Bitmap:
    - `_drbd_send_bitmap()`, `fill_bitmap_rle_bits()`, `send_bitmap_rle_or_plain()`, `drbd_queue_bitmap_io()`, `drbd_bitmap_io()`, `w_bitmap_io()` cover transfer and serialized whole-bitmap operations.
- Dependencies:
  - Uses nearly all major kernel subsystems present in DRBD: block layer, sockets/TCP, crypto, workqueues, timers, kthreads, procfs, IDR, RCU, debugfs, generic netlink.
  - Strongly coupled with other DRBD translation units through helpers declared in `drbd_int.h`, especially request-state updates (`_req_mod`), bitmap functions, worker/receiver entry points, and debugfs/netlink helpers.
- Integration role:
  - This is the central implementation file connecting the block-device frontend to DRBD’s network replication backend and persistent metadata layer.
  - It also contains the protocol framing policy, so negotiated version/features affect nearly every packet emitted here.
- Risks:
  - Concurrency is dense: `req_lock`, socket mutexes, RCU reads, krefs, completion refs, and thread state transitions all interleave.
  - Many send paths return partial/transport errors that escalate to state machine transitions (`C_TIMEOUT`, `C_BROKEN_PIPE`, `C_PROTOCOL_ERROR`).
  - Metadata validation is strict and layout-sensitive; incorrect offsets, stripe params, or bitmap geometry can prevent attach or imply corruption.
  - Zero-copy/network send behavior depends on page provenance and ack protocol; getting this wrong can expose use-after-free or data-mutation-on-wire issues.
  - Cleanup code is multi-stage and reference-counted; device deletion depends on correct IDR removal order and RCU grace periods.
- Study notes:
  - Good reading order inside this file: lifecycle setup -> thread model -> send/protocol helpers -> metadata -> bitmap IO.
  - `drbd_send_dblock()` is the key write replication path; `drbd_md_read()/sync()` are the key persistence paths.
  - Watch version gates around protocol 95/100 and feature flags like `DRBD_FF_WSAME` and `DRBD_FF_WZEROES`; they materially change packet format and limits.
