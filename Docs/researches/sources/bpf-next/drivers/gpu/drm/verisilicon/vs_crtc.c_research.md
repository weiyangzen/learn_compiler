# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc.c`
- Purpose: implements the CRTC half of the Verisilicon pipeline, including clock/vblank handling and programming display timing registers.
- Important symbols: `vs_crtc_atomic_enable()/disable()`, `vs_crtc_mode_set_nofb()`, `vs_crtc_mode_valid()`, `vs_crtc_mode_fixup()`, vblank hooks, and `vs_crtc_init()`.
- Dependencies/integration: uses per-output pixel clocks from `vs_dc`, regmap timing registers from `vs_crtc_regs.h`, DRM helper CRTC ops, and creates a primary plane via `vs_primary_plane_init()`.
- Risks/study notes: timing limits are bounded only by 15-bit register fields and clock roundability; negative sync polarity is applied by setting POL bits after a write, so mode-programming ordering deserves attention during debugging.
