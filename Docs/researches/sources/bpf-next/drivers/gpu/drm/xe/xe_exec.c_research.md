# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_exec.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_exec.c`
Purpose: implements the exec ioctl path for GPU command submission, including sync parsing, VM/userptr validation/rebind, job creation, dependency wiring, user fences, and submission-mode interaction. Important symbols: `xe_exec_fn()` for validation/rebind inside `drm_gpuvm_exec`, `xe_exec_ioctl()`, `XE_MAX_JOB_COUNT_PER_EXEC_QUEUE` enforcement, group execution-mode selection, and retry logic around `-EAGAIN`. Dependencies/integration: touches exec queues, VM locking, PM suspend blocking, validation context, sync/fence plumbing, long-running vs non-LR VM modes, SVM notifier locks, and hardware engine-group mode handling. Risks/study notes: the `!args->num_batch_buffer` path is a fence-only/update path rather than actual batch submission; many checks are front-loaded with `XE_IOCTL_DBG`; once `xe_sched_job_arm()` runs, errors are converted into job failure semantics instead of unwind; mode acquisition via `xe_hw_engine_group_get_mode()` must be paired with `xe_hw_engine_group_put()` on exit.
