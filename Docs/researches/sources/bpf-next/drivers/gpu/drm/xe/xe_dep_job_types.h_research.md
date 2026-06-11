# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_dep_job_types.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dep_job_types.h`
- Purpose: declares a tiny generic “dependency job” abstraction layered on DRM scheduler jobs.
- Important symbols/configuration: `struct xe_dep_job_ops` with `run_job` / `free_job`, and `struct xe_dep_job` embedding `struct drm_sched_job`.
- Dependencies: DRM GPU scheduler types.
- Integration role: provides a common job shape so one dependency scheduler can execute heterogeneous deferred tasks once their fence dependencies resolve.
- Risks: correctness depends on each concrete job supplying valid ops and managing its own memory/lifetime.
- Study notes: this is intentionally minimal; the interesting behavior lives in the scheduler wrapper.
