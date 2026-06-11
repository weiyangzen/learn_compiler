# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-mem2mem.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-mem2mem.c`
Purpose: core mem2mem framework for V4L2/vb2 devices, covering job scheduling, queue helpers, stream lifecycle, request integration, and optional media-controller registration.

Important symbols/configuration:
- State bits: `TRANS_QUEUED`, `TRANS_RUNNING`, `TRANS_ABORT`, `QUEUE_PAUSED`.
- Queue offset discriminator: `DST_QUEUE_OFF_BASE` for CAPTURE mmap offsets.
- Device/context structs: `struct v4l2_m2m_dev`, queue-context access via `get_queue_ctx()`.
- Ready-queue helpers: `v4l2_m2m_next_buf`, `v4l2_m2m_last_buf`, `v4l2_m2m_buf_remove*`, `v4l2_m2m_buf_queue`.
- Scheduler: `__v4l2_m2m_try_queue`, `v4l2_m2m_try_run`, `v4l2_m2m_try_schedule`, `v4l2_m2m_job_finish`, `v4l2_m2m_buf_done_and_job_finish`, `v4l2_m2m_cancel_job`.
- Buffer/ioctl/file-op helpers: `v4l2_m2m_reqbufs/querybuf/qbuf/dqbuf/prepare_buf/create_bufs/expbuf/streamon/streamoff/poll/mmap`.
- Drain/LAST-buffer helpers: `v4l2_update_last_buf_state`, `v4l2_m2m_last_buffer_done`, stop/start-streaming state updates.
- MC registration under `CONFIG_MEDIA_CONTROLLER`: `v4l2_m2m_register_media_controller`, `..._unregister_media_controller`.

Dependencies/integration:
- Heavy integration with vb2 (`vb2_queue`, `vb2_*` ioctls, done queues, request objects), V4L2 fh/dev/event layers, media-controller entities/interfaces, and driver callbacks in `struct v4l2_m2m_ops`.
- Driver must provide `device_run`; may also provide `job_ready`, `job_abort`, and queue init callback for `v4l2_m2m_ctx_init()`.
- Supports request API ordering guarantees and special held-capture-buffer flow via `VB2_V4L2_FL_SUPPORTS_M2M_HOLD_CAPTURE_BUF`.

Risks:
- Concurrency is subtle: scheduling and cancellation cross spinlocks, wait queues, workqueues, and driver callbacks.
- `v4l2_m2m_buf_remove_by_buf()` assumes the buffer is in `rdy_queue`; misuse would corrupt list state.
- `v4l2_m2m_register_media_controller()` has dead code `return 0;` after `return ret;`, suggesting cleanup/maintenance debt.
- Hold-capture-buffer semantics and drain state transitions are easy to get wrong in drivers.

Study notes:
- This file is the kernel-side scheduler contract for codec/scaler mem2mem drivers.
- Follow the lifecycle: queue buffer -> ready queue -> job queue -> `device_run` -> buffer done/job finish.
- The CAPTURE mmap offset rebasing is important ABI behavior for userspace.
