# Research: sources/bpf-next/drivers/gpu/drm/i915/vlv_suspend.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/vlv_suspend.h`
Header declaring VLV suspend lifecycle APIs and the resume/suspend transition helpers. Integration role is simple platform hook exposure. Study note: only Valleyview allocates the saved-state buffer, while CHV still uses runtime paths that skip buffer allocation.
