# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ovl.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ovl.c`
- Purpose: overlay/compositor driver for OVL blocks, handling layer formats, blending, rotation/reflection, AFBC, vblank IRQs, and per-layer enable/disable.
- Important symbols/config: `struct mtk_disp_ovl_data` describes per-SoC register offsets/capabilities (`layer_nr`, `gmc_bits`, `supports_afbc`, `supports_clrfmt_ext`, `blend_modes`); format conversion is centralized in `mtk_ovl_fmt_convert()`; 10-bit RGB uses the normal color format plus `DISP_REG_OVL_CLRFMT_EXT`.
- Dependencies/integration: consumes `struct mtk_plane_state`/`mtk_plane_pending_state`, DRM format metadata, CMDQ helpers, and exposes capability queries (`get_formats`, `get_blend_modes`, `layer_nr`) for plane/CRTC setup.
- Risks: public layer helpers do not visibly bounds-check `idx` against `layer_nr`; AFBC programming assumes pending header address/pitch fields are already prepared; YUV rotation is explicitly rejected; IRQ handler clears status even if no callback is registered and then returns `IRQ_NONE`.
- Study notes: blending behavior is subtle: on newer SoCs premultiplied vs coverage mode affects hardware color-format selection, while `OVL_CONST_BLEND` is used to ignore missing pixel alpha for XRGB-like formats.
