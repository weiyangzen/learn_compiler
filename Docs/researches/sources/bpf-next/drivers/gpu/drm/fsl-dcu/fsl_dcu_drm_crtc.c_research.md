# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.c

Source group: `group-001640-066a975c778d`
Grouped report: `Docs/researches/groups/group-001640-066a975c778d_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.c`
- Purpose: DRM CRTC implementation for the Freescale DCU controller, handling mode programming, enable/disable, register commit, and vblank event delivery.
- Important symbols: `fsl_dcu_drm_crtc_atomic_flush()` pushes register updates via `DCU_UPDATE_MODE_READREG` and arms/sends pending vblank events; `fsl_dcu_drm_crtc_mode_set_nofb()` translates DRM mode plus connector bus flags into DCU sync/polarity/timing registers using `videomode`; `fsl_dcu_drm_crtc_create()` initializes planes and the CRTC.
- Dependencies/integration: depends on `struct fsl_dcu_drm_device` holding `regmap`, `pix_clk`, connector, and `drm`; uses DRM atomic/vblank helpers and regmap-backed MMIO rather than raw `readl/writel`.
- Behavior: enable path prepares the pixel clock, switches DCU mode to normal, commits registers, and enables vblank; disable path disables planes on the CRTC, turns off vblank, sets DCU mode off, commits, and ungates the pixel clock.
- Risks/study notes: `clk_prepare_enable()` and `clk_set_rate()` return values are ignored in visible paths; `fsl_dcu_drm_init_planes()` is called before primary-plane creation, so full plane topology depends on external file behavior not shown here.
