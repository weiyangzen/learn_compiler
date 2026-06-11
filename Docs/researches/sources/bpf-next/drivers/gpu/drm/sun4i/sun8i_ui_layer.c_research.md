# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_layer.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_layer.c`
Purpose: DRM plane implementation for UI layers on the sun8i mixer, covering format checks, attribute programming, optional scaling, and DMA buffer setup.

- Important symbols: `sun8i_ui_layer_atomic_check()` rejects YUV formats and constrains scaling based on `cfg->scaler_mask`; `sun8i_ui_layer_update_attributes()` sets alpha mode, hardware format, and enable bit; `sun8i_ui_layer_update_coord()` programs sizes and chooses UI scaler vs VI scaler on `DE33`; `sun8i_ui_layer_update_buffer()` writes pitch and base address.
- Dependencies: DRM atomic helpers, DMA GEM framebuffer helpers, mixer format translation via `sun8i_mixer_drm_format_to_hw()`, UI/VI scaler helpers, regmap register access.
- Integration role: one DRM universal plane per UI channel, initialized by `sun8i_ui_layer_init_one()`, with alpha and zpos properties exposed to userspace.
- Risks/study notes: update path only writes low 32 bits of DMA address; scaling decision treats fractional source offsets (`hphase/vphase`) as scaler activation triggers; for `DE33`, UI content reuses VI scaler setup path, so cross-reading `sun8i_vi_scaler*` is necessary.
