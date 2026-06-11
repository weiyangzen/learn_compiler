# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_job.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_job.c`
- Purpose: core IVPU job submission path, command-queue lifecycle, doorbell registration, job completion, abort/recovery interaction, and DRM ioctl entrypoints for legacy submit and managed command queues.
- Important symbols: `ivpu_cmdq_*` manages queue alloc/register/reset/destroy; `ivpu_job_submit()` inserts jobs into `submitted_jobs_xa`; `ivpu_job_prepare_bos_for_submit()` binds BOs, validates command/preemption buffers, and installs reservation fences; `ivpu_job_done_callback()` consumes FW job-done IPC; `ivpu_context_abort_work_fn()` coordinates MMU-fault/engine-reset fallout.
- Dependencies: tightly coupled to BO management (`ivpu_bo_*`), MMU fault state (`ivpu_mmu_*`), FW/IPC/JSM control (`ivpu_jsm_*`, `ivpu_ipc_consumer_*`), runtime PM (`ivpu_rpm_get/put`), tracepoints, and shared ABI structs from `vpu_jsm_api.h` / `vpu_boot_api.h`.
- Integration role: bridges userspace DRM submit ioctls to FW-visible `vpu_job_queue` entries and uses `dma_fence` plus GEM reservations to synchronize shared buffers with the rest of DRM.
- Risks: locking is nontrivial (`submitted_jobs_lock` plus `file_priv->lock`), with reset/abort paths intentionally interleaving; queue-full and XA allocation failures are surfaced late in submit; `ivpu_cmdq_unregister()` ignores intermediate JSM errors and still erases local state; job completion mutates BO status through `job->bos[0]`, so command buffer position is ABI-significant.
- Study notes: legacy submit maps priority through `ivpu_job_to_jsm_priority()` and always uses `cmdq_id == 0`; managed command queues allow userspace-supplied preemption buffers; HW scheduling mode adds `CREATE_CMD_QUEUE`, scheduling properties, engine-reset handling, and post-reset engine resume.
