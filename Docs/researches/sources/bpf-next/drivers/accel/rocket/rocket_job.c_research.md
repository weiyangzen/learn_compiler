# Research: sources/bpf-next/drivers/accel/rocket/rocket_job.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_job.c`
- Purpose: Rocket job submission/execution engine on top of DRM GPU scheduler, including user task copy-in, BO dependency handling, hardware programming, IRQ completion, timeout reset, and per-file scheduler entities.
- Important symbols/configuration: `JOB_TIMEOUT_MS`, fence helpers, `rocket_copy_tasks()`, `rocket_job_hw_submit()`, scheduler backend ops, IRQ handlers, and `rocket_ioctl_submit()`.
- Dependencies: DRM scheduler/fences/reservations, GEM lookup helpers, IOMMU attach/detach, runtime PM, core MMIO accessors, and platform IRQs.
- Integration role: converts user job arrays into scheduled work on any core, serializes per-core execution, and signals completion through explicit and implicit fences.
- Risks: `rocket_job_irq_handler_thread()` calls `iommu_detach_group(NULL, iommu_group_get(core->dev))` instead of using the attached job domain/core group directly, which looks inconsistent with `rocket_job_run()`. `rocket_ioctl_submit()` ignores `rocket_ioctl_submit_job()` return values inside the loop, so later submission failures may be silently dropped while ioctl still returns success. Timeout/reset flow stops and restarts the scheduler but assumes PM and IOMMU state stay balanced across all failure paths.
