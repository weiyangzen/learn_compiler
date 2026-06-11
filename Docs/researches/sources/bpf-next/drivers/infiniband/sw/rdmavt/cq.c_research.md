# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/cq.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/cq.c`
Purpose: generic completion queue implementation for `rdmavt`, supporting both kernel and userspace queues, notification, resize, and deferred completion callbacks.

Important symbols: `rvt_cq_enter()`, `rvt_create_cq()`, `rvt_destroy_cq()`, `rvt_req_notify_cq()`, `rvt_resize_cq()`, `rvt_poll_cq()`, `rvt_driver_cq_init()`, and `rvt_cq_exit()`. Completion callbacks run on a dedicated high-priority per-CPU workqueue via `send_complete()`.

Dependencies/integration: uses RDMA UAPI atomic head/tail accessors for user queues, `rvt_mmap_info` for mmap exposure, and driver params in `rvt_dev_info`. It is shared infrastructure for providers built on `rdmavt`.

Risks/study notes: user head/tail are treated as potentially corrupted and sanitized on every path. CQ overflow triggers an async CQ error event and latches `cq_full`. Resize carefully copies live entries while holding the CQ lock.
