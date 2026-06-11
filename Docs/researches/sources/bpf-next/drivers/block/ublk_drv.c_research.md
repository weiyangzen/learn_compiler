# Research: sources/bpf-next/drivers/block/ublk_drv.c

Source group: `group-001069-badec2ec3b93`
Grouped report: `Docs/researches/groups/group-001069-badec2ec3b93_research.md`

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
