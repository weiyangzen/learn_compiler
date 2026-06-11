# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_types.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_types.h`
- Purpose: core `struct xe_guc` definition plus embedded ID/doorbell manager types.
- Important symbols/configuration: `submission_state` contains GuC ID manager, `exec_queue_lookup` xarray, `stopped/reset_blocked` atomics, lock, enable/init flags, and `fini_wq`; other major submodules include `fw`, `ct`, `ads`, `pc`, `relay`, `engine_activity`, and hwconfig state.
- Dependencies/integration: central aggregation point for nearly all GuC-related subsystems; comments document that ID and doorbell managers rely on `submission_state.lock`.
- Study notes: understanding this struct is necessary before reading submission, CT, relay, and firmware flows; lock ownership and lifetime semantics matter.
