# Research: sources/bpf-next/fs/fuse/dev_uring.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/dev_uring.c`
- **Purpose:** Alternative FUSE userspace transport over `io_uring`, using registered ring entries instead of read/write on `/dev/fuse`.
- **Important symbols:** Module parameter `enable_uring`; `fuse_uring_cmd` handles `FUSE_IO_URING_CMD_REGISTER` and `FUSE_IO_URING_CMD_COMMIT_AND_FETCH`; ring structures are managed by `fuse_uring_create`, `fuse_uring_create_queue`, and `fuse_uring_create_ring_ent`; request movement uses `fuse_uring_queue_fuse_req`, `fuse_uring_queue_bq_req`, `fuse_uring_send_next_to_ring`, and `fuse_uring_commit`; teardown/abort logic includes `fuse_uring_abort_end_requests`, `fuse_uring_stop_queues`, and async stop work.
- **Dependencies/config:** Built under `CONFIG_FUSE_IO_URING`; uses `io_uring_cmd`, task work completion, user iov imports, per-CPU queue selection, and shared FUSE request infrastructure.
- **Integration role:** Replaces the `fuse_iqueue_ops.send_req` path when the ring is fully registered and marked ready, while still falling back to classic mechanisms for forgets/interrupts.
- **Risks:** State machine for `enum fuse_ring_req_state` is intricate, and teardown handles cancel races explicitly because entries may be directly referenced by io-uring cancellation paths. Notifications over io-uring are explicitly unsupported here.
- **Study notes:** Compare this file directly against `dev.c`: register corresponds roughly to “daemon ready to receive”, commit/fetch combines reply submission and next-request fetch, and readiness flips `fiq->ops` to io-uring mode.
