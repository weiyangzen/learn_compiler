# Research: sources/bpf-next/drivers/gpu/drm/vgem/vgem_drv.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/vgem/vgem_drv.h`
- Purpose: internal vgem declarations for per-file fence tracking and ioctl entry points.
- Important symbols: `struct vgem_file { idr fence_idr; mutex fence_mutex; }`, fence open/close helpers, and ioctl prototypes.
- Integration role: shared contract between core driver and fence implementation.
- Risks/study notes: fence IDs are per-file, not global.
