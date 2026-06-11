# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.c`
- Purpose: implements the single RZ/G2L DU CRTC, including timing register programming, start/stop sequencing, page-flip completion, vblank control, and VSP-driven atomic flush.
- Important symbols: `rzg2l_du_crtc_set_display_timing()` programs `DU_DITR*`/`DU_PBCR0`; `rzg2l_du_crtc_get()/put()` manage clocks and reset; `rzg2l_du_crtc_atomic_*` hooks integrate event handling and VSP flush.
- Dependencies/configuration: depends on device clocks (`aclk`, `pclk`, `vclk`), reset control, DRM atomic/vblank helpers, and `rzg2l_du_vsp_*`.
- Integration role: central display pipe control for the RZ/G2L driver; it owns hardware enablement while the VSP owns plane composition.
- Risks: `clk_prepare_enable(rcrtc->rzg2l_clocks.dclk)` inside timing setup has no error handling and may be called repeatedly; page-flip timeout fallback forcibly completes events after 50 ms.
- Study notes: this file is intentionally simple because composition and memory handling are delegated to VSP; the only CRTC state extension currently visible is `outputs`.
