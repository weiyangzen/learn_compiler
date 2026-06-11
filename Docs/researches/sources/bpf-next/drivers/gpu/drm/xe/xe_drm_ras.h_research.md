# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_drm_ras.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_drm_ras.h`
Purpose: small RAS init header plus severity iteration macro. Important symbols: `for_each_error_severity(i)`, `xe_drm_ras_init()`. Dependencies/integration: assumes `DRM_XE_RAS_ERR_SEV_MAX` from UAPI-visible DRM headers. Risks/study notes: no local includes for those enums/macros, so include ordering matters.
