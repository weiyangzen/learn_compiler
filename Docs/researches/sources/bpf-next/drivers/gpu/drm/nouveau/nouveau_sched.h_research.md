# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sched.h

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sched.h`
Purpose: declares scheduler/job abstractions used by higher-level nouveau async work such as VM bind jobs. Important symbols: `struct nouveau_job`, `struct nouveau_job_args`, `struct nouveau_sched`, `struct nouveau_job_ops`, `to_nouveau_job()`, and exported helpers like `nouveau_job_submit()` / `nouveau_sched_create()`. Dependencies/integration: exposes DRM scheduler types, GPUVM exec, syncobj arrays, and reservation usage to callers. Risks/study notes: `ops->free` owns final object destruction, so callers must match allocation/lifecycle conventions exactly.
