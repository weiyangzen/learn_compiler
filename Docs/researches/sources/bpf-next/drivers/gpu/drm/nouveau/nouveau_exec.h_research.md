# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_exec.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_exec.h`
Header for EXEC job data structures and helpers. It defines user-prepared `struct nouveau_exec_job_args`, runtime `struct nouveau_exec_job`, ioctl prototype, and `nouveau_exec_push_max_from_ib_max()`.

Integration role is narrow but important: it standardizes the scheduler-facing job container used by `nouveau_exec.c`. The inline push-count helper enforces a conservative IB limit so the ring does not run dry and leaves room for one HW fence slot.

Study note: the `push_max` formula is part of ABI-visible validation behavior because ioctl reject/accept depends on it.
