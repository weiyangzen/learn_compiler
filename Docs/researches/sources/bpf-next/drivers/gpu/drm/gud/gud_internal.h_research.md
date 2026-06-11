# Research: sources/bpf-next/drivers/gpu/drm/gud/gud_internal.h

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gud/gud_internal.h`
- Purpose: private shared definitions for the GUD driver family.
- Important symbols: `struct gud_device`, USB transfer prototypes, flush/CRTC/plane helper prototypes, internal transfer formats `GUD_DRM_FORMAT_R1` and `GUD_DRM_FORMAT_XRGB1111`, and conversion helpers between protocol pixel formats and DRM fourcc/display modes.
- Dependencies/integration: included by both connector and pipe/core modules; the inline helpers are the common translation layer between DRM objects and GUD protocol requests.
- Risks: `struct gud_device` mixes transport state, damage tracking, and statistics, so locking discipline (`ctrl_lock`, `damage_lock`) is central; internal pseudo-fourcc formats are intentionally not exposed to userspace.
- Study notes: this header is the best compact map of GUD’s internal architecture and data ownership.
