# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_crtc.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_crtc.h`
Small interface header exposing `sti_crtc_init()`, `sti_crtc_vblank_cb()`, and `sti_crtc_is_main()`. Integration role: lets compositor, tvout, and VTG-facing code work with mixer-backed CRTCs without exposing implementation. Low risk; mostly wiring.
