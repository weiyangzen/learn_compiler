# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_perfmon.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_perfmon.c`
- Purpose: performance-counter catalog selection and perfmon object lifecycle/ioctls.
- Key symbols: `v3d_v42_performance_counters`, `v3d_v71_performance_counters`, `v3d_perfmon_init/start/stop/find`, perfmon create/destroy/get-values/get-counter/set-global ioctls.
- Dependencies/integration: tied to per-file xarray storage and active/global perfmon state on `v3d_dev`; programs V3D performance-counter registers at job boundaries.
- Risks: global perfmon operations have refcount/ownership edge cases; `set_global` clear path returns early without dropping looked-up `perfmon`; capture/stop ordering matters if jobs/reset overlap.
