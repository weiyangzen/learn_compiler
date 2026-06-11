# Research: sources/bpf-next/drivers/block/drbd/drbd_int.h

Source group: `group-001061-7f251f86db20`
Grouped report: `Docs/researches/groups/group-001061-7f251f86db20_research.md`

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
