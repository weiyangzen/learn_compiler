# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_drm_ras_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_drm_ras_types.h`
Purpose: type storage for DRM RAS counters and per-device RAS state. Important symbols: `enum hardware_error`, `struct xe_drm_ras_counter`, `struct xe_drm_ras { node; info[...] }`. Dependencies/integration: depends on `<drm/xe_drm.h>` for component/severity counts and on `struct drm_ras_node`. Risks/study notes: `enum hardware_error` is defined here but not used in the visible subset; counter names are immutable pointers, counts are atomics.
