# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc.c

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc.c`
- Purpose: CRTC object creation/destruction plus vblank/event/update orchestration for atomic commits.
- Important symbols/configuration: `intel_pipe_update_start()/end()` implement the vblank-evasion critical section; `intel_crtc_vblank_on()/off()` manage DRM vblank state; `intel_crtc_init()` builds per-pipe CRTCs and planes; `intel_crtc_vblank_work()` runs deferred LUT loads when direct double-buffering/DSB is unavailable.
- Dependencies/integration: heavily connected to color, cursor, PSR, VRR, plane creation, debugfs, CRC, and DRM vblank work. `intel_color_crtc_init()` is called during CRTC creation, and color update decisions feed back into vblank work scheduling.
- Risks/study notes: commit timing is delicate because the code disables local IRQs inside the update window and manually arms events or deferred workers depending on commit type. Pipe reordering on discrete platforms (`A,C,B,D`) is a user-visible policy choice intended to preserve joiner flexibility.
