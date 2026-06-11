# Research: sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_crtc.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/logicvc/logicvc_crtc.c`
Purpose: CRTC implementation for LogiCVC, covering mode validation, atomic enable/disable sequencing, timing register programming, signal polarity setup, vblank interrupt masking, and event delivery. Important symbols are `logicvc_crtc_atomic_enable/disable`, `logicvc_crtc_enable_vblank`, `logicvc_crtc_vblank_handler`, and the helper/func tables wiring this into DRM. Risks/study notes: `logicvc_crtc_mode_valid()` returns `-EINVAL`/`0` instead of DRM `MODE_*` status codes, which is unusual for this API; study the event handoff around `drm_crtc_vblank_get/put()` because it is the core synchronization logic.
