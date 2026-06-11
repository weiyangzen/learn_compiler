# Research: sources/bpf-next/drivers/accel/rocket/rocket_job.h

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/rocket/rocket_job.h`
- Purpose: Rocket job/task type declarations and public scheduler/job helpers.
- Important symbols/configuration: `struct rocket_task` (`regcmd`, `regcmd_count`) and `struct rocket_job` fields for BO lists, task progress, fences, IOMMU domain, and refcount.
- Integration role: shared contract between submit path, scheduler backend, and IRQ/reset handling.
- Study notes: model supports multi-task jobs executed sequentially on hardware via `next_task_idx`, with scheduler-level and hardware-level fences separated.
