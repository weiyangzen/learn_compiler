# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_crtc.h

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_crtc.h`
- Purpose: public local definitions for the TIDSS CRTC object and extended CRTC state.
- Important symbols: `struct tidss_crtc` wraps `struct drm_crtc` with `hw_videoport`, pending flip `event`, and `framedone_completion`; `struct tidss_crtc_state` extends `drm_crtc_state` with `plane_pos_changed`, `bus_format`, and `bus_flags`; conversion macros `to_tidss_crtc()` and `to_tidss_crtc_state()`.
- Dependencies: DRM CRTC core types and kernel completion/wait primitives.
- Integration role: shared contract between `tidss_crtc.c` and other TIDSS components that need per-CRTC hardware routing or extra atomic-state metadata.
- Risks/study notes: the “must be first” comment on `tidss_crtc_state.base` is ABI-critical for container casting; any reordering would break state helper assumptions.
