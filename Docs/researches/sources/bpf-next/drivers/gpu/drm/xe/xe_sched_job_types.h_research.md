# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job_types.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job_types.h`
- Purpose: scheduler-job structs.
- Important symbols: `struct xe_job_ptrs`, `struct xe_sched_job`, `struct xe_sched_job_snapshot`.
- Integration role: shared schema between job creation, ring emitters, and debug/snapshot code.
- Study notes: flexible-array `ptrs[]` carries per-instance batch/head/fence state.
