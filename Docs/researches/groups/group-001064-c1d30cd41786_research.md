## `sources/bpf-next/drivers/block/drbd/drbd_state.c`
- Purpose: core DRBD state machine for per-device, per-connection, and resource-wide state transitions. It validates requested changes, normalizes them via `sanitize_state()`, commits them under `req_lock`, and defers side effects to worker context with `after_state_ch()` / `w_after_conn_state_ch()`.
- Important symbols:
  - Snapshot/notification path: `remember_old_state()`, `remember_new_state()`, `copy_old_to_new_state_change()`, `broadcast_state_change()`, `forget_state_change()`.
  - Validation path: `is_valid_state()`, `is_valid_soft_transition()`, `is_valid_conn_transition()`, `is_valid_transition()`, `sanitize_state()`.
  - Request/commit path: `drbd_change_state()`, `drbd_req_state()`, `_drbd_request_state()`, `_drbd_set_state()`, `_conn_request_state()`, `conn_request_state()`.
  - Aggregation helpers: `conn_highest_role()`, `conn_highest_peer()`, `conn_highest_disk()`, `conn_lowest_disk()`, `conn_highest_pdsk()`, `conn_lowest_conn()`.
- Dependencies/configuration: tightly coupled to DRBD internals from `drbd_int.h`, `drbd_protocol.h`, `drbd_req.h`, and `drbd_state_change.h`; uses kernel `kref`, `idr`, RCU, wait queues, timers, completions, and work queues. Policy decisions depend on fencing config, network config (`two_primaries`, `verify_alg`), protocol version, and resource options like `on_no_data`.
- Integration role: this is the bridge between admin/receiver requests and the rest of DRBD runtime. It updates `device->state`, mirrors some bits onto `resource->susp*`, triggers metadata flag updates, starts/stops receiver behavior, queues bitmap/resync work, emits userspace notifications, and informs peers with protocol messages.
- Risks:
  - Locking is delicate: state mutation requires `req_lock`, some request paths add `state_mutex`/`cstate_mutex`, and several waits intentionally drop/reacquire locks.
  - `_drbd_set_state()` commits state before allocating/queueing `after_state_ch` side effects; if `ascw` allocation fails, state changes persist but deferred follow-up is skipped except for a log.
  - `remember_old_state()` assumes stable device/connection enumeration under `req_lock`; peer-device indexing depends on iterating connections in a consistent order.
  - `sanitize_state()` performs implicit upgrades/downgrades and connection rewrites, so requested state is often not the committed state.
- Study notes: follow two main flows: `drbd_request_state()` -> `drbd_req_state()` -> `_drbd_set_state()` for per-device changes, and `conn_request_state()` -> `_conn_request_state()` -> `conn_set_state()` for connection-wide changes. `after_state_ch()` contains most real-world behavior: resync/verify starts, detach handling, UUID updates, peer notifications, bitmap writes, and fence/no-data resume logic.

## `sources/bpf-next/drivers/block/drbd/drbd_state.h`
- Purpose: public state-transition interface and macro layer for building readable state masks/values.
- Important symbols:
  - Mutation macros: `NS`, `NS2`, `NS3` create `(mask, value)` pairs; `_NS`, `_NS2`, `_NS3` construct full next-state values from the current device state.
  - Bit masks such as `role_MASK`, `conn_MASK`, `susp_MASK`.
  - `enum chg_state_flags` defines semantics like `CS_HARD`, `CS_VERBOSE`, `CS_WAIT_COMPLETE`, `CS_SERIALIZE`, `CS_LOCAL_ONLY`, display-control bits `CS_DC_*`, and `CS_INHIBIT_MD_IO`.
  - `union drbd_dev_state` packs role/peer/conn/disk/pdsk and pause bits into an endian-sensitive bitfield.
- Dependencies/configuration: relies on `union drbd_state`, DRBD enums, and `drbd_read_state()` from other headers. Bitfield layout is ABI-sensitive to `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`.
- Integration role: consumed throughout DRBD to express state updates concisely and consistently; also exports the transition APIs and aggregation helpers used by worker, receiver, and admin code.
- Risks:
  - Macro API is compact but easy to misuse; callers must know whether a callee expects `(mask, val)` or a fully materialized next-state.
  - `CS_ORDERED` and `CS_DC_MASK` use additive composition rather than bitwise `|`; numerically safe here because members are disjoint powers of two, but stylistically easy to misread.
  - Packed bitfields make layout assumptions explicit; any enum growth beyond allocated widths would be dangerous.
- Study notes: treat `NS(...)` as the normal external request form and `_NS(...)` as the locked/internal form. The header comment accurately describes the intended calling convention.

## `sources/bpf-next/drivers/block/drbd/drbd_state_change.h`
- Purpose: defines the snapshot structures used to capture old/new state across resource, connection, device, and peer-device scopes for notifications and post-change processing.
- Important symbols:
  - `struct drbd_resource_state_change`
  - `struct drbd_device_state_change`
  - `struct drbd_connection_state_change`
  - `struct drbd_peer_device_state_change`
  - `struct drbd_state_change` aggregate with inline `resource[1]` plus pointer-based arrays for the rest.
- Dependencies/configuration: depends on DRBD enum types and kernel `list_head`; notification prototypes depend on `struct sk_buff` and `enum drbd_notification_type`.
- Integration role: allocated in `drbd_state.c` before mutation, filled with `[OLD]` and `[NEW]` values, then consumed by `broadcast_state_change()` and netlink-style notifier helpers.
- Risks:
  - `peer_devices` is stored as a flattened `n_devices * n_connections` array; readers must preserve the original enumeration order.
  - Lifetime is manual: `remember_old_state()` increments krefs, `forget_state_change()` must release them.
- Study notes: the structures are optimized for batched notification emission, not for random access. The `[2]` arrays encode old/new without separate object copies.

## `sources/bpf-next/drivers/block/drbd/drbd_strings.c`
- Purpose: string tables for DRBD connection states, roles, disk states, and state-transition error codes.
- Important symbols:
  - Tables: `drbd_conn_s_names`, `drbd_role_s_names`, `drbd_disk_s_names`, `drbd_state_sw_errors`.
  - Accessors: `drbd_conn_str()`, `drbd_role_str()`, `drbd_disk_str()`, `drbd_set_st_err_str()`.
- Dependencies/configuration: includes `<linux/drbd.h>` for enum values and `drbd_strings.h` for prototypes.
- Integration role: used heavily by the state machine and worker paths for logging, diagnostics, and userspace-visible error reporting.
- Risks:
  - Tables must stay synchronized with enum definitions; sparse designated initializers help, but missing entries would silently produce `NULL` if enum space changes unexpectedly.
  - `drbd_set_st_err_str()` depends on negative enum values indexing `drbd_state_sw_errors` by `-err`.
- Study notes: the comments in `drbd_state.c` referencing “See `drbd_state_sw_errors`” point here; this file is the canonical message mapping for state validation failures.

## `sources/bpf-next/drivers/block/drbd/drbd_strings.h`
- Purpose: lightweight declaration header for DRBD string conversion helpers.
- Important symbols: prototypes for `drbd_conn_str`, `drbd_role_str`, `drbd_disk_str`, `drbd_set_st_err_str`.
- Dependencies/configuration: expects DRBD enum types to be visible to includers.
- Integration role: included anywhere DRBD wants stable enum-to-string logging without pulling in the table definitions.
- Risks: minimal; the main maintenance point is keeping prototypes aligned with `drbd_strings.c`.
- Study notes: no policy here, only logging API surface.

## `sources/bpf-next/drivers/block/drbd/drbd_vli.h`
- Purpose: header-only implementation of DRBD’s variable-length integer and bitstream utilities, used for compressed bitmap/run-length encoding.
- Important symbols:
  - Encoding table macro `VLI_L_1_1()` describing prefix/data-bit levels.
  - VLI primitives: `vli_decode_bits()`, `__vli_encode_bits()`, `vli_encode_bits()`.
  - Bitstream types/helpers: `struct bitstream_cursor`, `struct bitstream`, `bitstream_cursor_reset()`, `bitstream_cursor_advance()`, `bitstream_init()`, `bitstream_rewind()`, `bitstream_put_bits()`, `bitstream_get_bits()`.
- Dependencies/configuration: kernel integer/error helpers (`u64`, `u8`, `EINVAL`, `ENOBUFS`, `EOVERFLOW`), endian conversion via `le64_to_cpu`, and `memcpy`/`memset`. The encoding assumes little-endian bitstream order at the protocol level, independent of host CPU endianness.
- Integration role: provides the low-level codec for compact bitmap transfer, especially useful for large sparse/incompressible replication bitmaps.
- Risks:
  - Bit-level code is subtle: cursor math, padding handling, and mixed byte/bit alignment are easy to get wrong.
  - `vli_decode_bits()` `BUG()`s on malformed table assumptions rather than returning an error.
  - `bitstream_get_bits()` may return fewer bits than requested near end-of-stream; callers must handle partial reads correctly.
- Study notes: read the big comment block first; it explains why DRBD chose this specific prefix code. The actual table is generated via `LEVEL(...)` expansions, so understanding the macro pattern is key.

## `sources/bpf-next/drivers/block/drbd/drbd_worker.c`
- Purpose: sender/worker-thread implementation for DRBD I/O completion handling, resync/online-verify scheduling, bitmap persistence, peer protocol work items, and deferred device cleanup.
- Important symbols:
  - Endio/completion path: `drbd_md_endio()`, `drbd_peer_request_endio()`, `drbd_request_endio()`, `drbd_endio_read_sec_final()`, `drbd_endio_write_sec_final()`.
  - Checksum/verify helpers: `drbd_csum_ee()`, `drbd_csum_bio()`, `w_e_send_csum()`, `w_e_end_csum_rs_req()`, `w_e_end_ov_req()`, `w_e_end_ov_reply()`.
  - Resync control: `drbd_rs_controller()`, `drbd_rs_number_requests()`, `make_resync_request()`, `make_ov_request()`, `drbd_start_resync()`, `drbd_resync_finished()`, `drbd_rs_controller_reset()`.
  - Worker loop/infrastructure: `do_unqueued_work()`, `wait_for_work()`, `drbd_worker()`, `get_work_bits()`.
  - Resync ordering helpers: `_drbd_may_sync_now()`, `drbd_pause_after()`, `drbd_resume_next()`, `resume_next_sg()`, `suspend_other_sg()`.
- Dependencies/configuration: depends on a broad slice of DRBD internals (`drbd_int.h`, `drbd_protocol.h`, `drbd_req.h`) plus block layer, timers, workqueues, crypto shash, socket/TCP state, bitmap helpers, and metadata APIs.
- Integration role: executes most deferred runtime behavior after state changes. It sends protocol packets, reacts to local/peer I/O completion, drives resync/verify traffic, writes metadata/bitmaps, handles detach/go-diskless transitions, and is the main consumer of the sender work queue.
- Risks:
  - Many paths assume specific execution context (`worker.task`, IRQ-safe endio, atomic vs sleepable sections); violating that would be severe.
  - Several comments explicitly document corruption/panic scenarios around aborted local requests and delayed lower-level completion.
  - Flow control is distributed across socket buffer pressure, bitmap state, pending counters, timers, and protocol version gates; debugging stalled resync requires tracing multiple counters/flags.
  - Cleanup ordering matters: disk detach and `put_ldev()` sequencing protect against use-after-free of backing device state.
- Study notes: useful execution path anchors are `drbd_worker()` for queue processing, `drbd_start_resync()` for entering sync states, `make_resync_request()` / `make_ov_request()` for generating work, and `drbd_resync_finished()` for exit behavior and UUID/bitmap finalization.
