# Research: sources/bpf-next/include/drm/drm_device.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_device.h`
Defines the top-level `drm_device` object and a few related enums/structs for wedge recovery and switcheroo power state. `drm_device` aggregates driver identity, minors, managed-resource state, master/file/client lists, vblank/event infrastructure, mode config, object naming/VMA managers, fbdev emulation, and debugfs root. Dependencies span core kernel infra (`kref`, `mutex`, `idr`, lists, atomics) plus DRM mode config and optional transparent hugepage support. This is the ownership hub for almost all other objects; major study points are lifetime/refcounting, per-device feature masking, and the separation between static driver features and runtime device capabilities.
