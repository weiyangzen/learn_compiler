# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.c`
- Purpose: implements the SH Mobile LCDC CRTC, encoder, and connector logic, including hardware timing setup, page-flip/vblank handling, legacy panel bridge fallback, and bus-format-to-register translation.
- Important symbols: `shmob_drm_crtc_setup_geometry()` maps connector bus format and mode timing into LCDC registers; `shmob_drm_crtc_atomic_enable()/disable()` sequence runtime PM, reset, dot clock, geometry, and output enable; `shmob_drm_encoder_create()` and `shmob_drm_connector_create()` support both modern bridge and legacy platform-data modes.
- Dependencies/configuration: depends on LCDC register helpers from `shmob_drm_regs.h`, DRM atomic helpers, runtime PM, panel/bridge/of helpers, and optional platform data with `videomode`.
- Integration role: much of the display stack lives here, not just the CRTC, because the driver supports both DT/bridge and legacy pdata connector paths.
- Risks: hardware waits are busy loops or fixed 50 ms page-flip timeouts; the legacy `page_flip` path bypasses full atomic commit flow and directly swaps the primary plane FB state.
- Study notes: this file mixes modern DRM atomic hooks with substantial legacy support; separating “CRTC core” from “legacy encoder/connector” while reading helps.
