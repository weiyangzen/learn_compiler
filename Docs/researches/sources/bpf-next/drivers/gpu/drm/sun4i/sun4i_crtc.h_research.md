# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_crtc.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_crtc.h`
- Purpose: small header defining the sun4i CRTC wrapper and init entry point.
- Important symbols: `struct sun4i_crtc`, `drm_crtc_to_sun4i_crtc()`, `sun4i_crtc_init()`.
- Dependencies: forward use of `sunxi_engine` and `sun4i_tcon`.
- Integration role: lets the wider driver treat the DRM CRTC plus engine/TCON linkage as one object.
- Risks: minimal; all behavior is in the `.c`.
- Study notes: only extra runtime state beyond `drm_crtc` is a cached pending vblank event pointer and backend/tcon references.
