# Research: sources/bpf-next/drivers/block/drbd/drbd_state.c

Source group: `group-001064-c1d30cd41786`
Grouped report: `Docs/researches/groups/group-001064-c1d30cd41786_research.md`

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
