# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_drv.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_drv.h`
Defines `struct sti_private`, the cross-driver `drm_device->dev_private` payload with compositor pointer, plane z-order property placeholder, and DRM device pointer. Also declares external platform drivers for subcomponents. Integration role: lightweight registry for shared state. Risk: `plane_zorder_property` is declared but not used in visible code.
