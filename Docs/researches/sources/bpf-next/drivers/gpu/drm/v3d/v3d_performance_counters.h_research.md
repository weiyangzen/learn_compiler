# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_performance_counters.h

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_performance_counters.h`
- Purpose: shared metadata types describing performance counters and platform perfmon capability.
- Key symbols: `struct v3d_perf_counter_desc`, `struct v3d_perfmon_info`.
- Integration role: consumed by `v3d_perfmon.c` and ioctl reporting.
- Study note: this is metadata-only, but it forms part of user-visible query semantics.
