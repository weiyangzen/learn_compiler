# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_encoder.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_encoder.c`
Minimal DRM encoder implementation that mostly forwards timing information into the DSS output pipeline. `omap_encoder_mode_set()` reconstructs a `videomode`, patches missing DE/pixel/sync polarity flags from bridge and connector bus flags, and pushes timings with `dss_mgr_set_timings()`. Depends on DRM bridge/connector structures, `omap_drv.h`, and DSS timing helpers; integration role is the thin encoder object between bridges/connectors and the DSS manager. Risk/study note: the file documents a real impedance mismatch between `drm_display_mode` and `videomode`; the polarity “hack” is important for correctness.
