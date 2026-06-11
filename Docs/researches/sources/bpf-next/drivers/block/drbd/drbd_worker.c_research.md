# Research: sources/bpf-next/drivers/block/drbd/drbd_worker.c

Source group: `group-001064-c1d30cd41786`
Grouped report: `Docs/researches/groups/group-001064-c1d30cd41786_research.md`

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
