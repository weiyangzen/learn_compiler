# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_gamma.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_gamma.c`
- Purpose: DRM DDP gamma block driver that programs hardware LUTs, output size, optional dithering, and start/stop/clock control for MediaTek display pipelines.
- Important symbols/config: `struct mtk_disp_gamma_data` captures SoC quirks (`has_dither`, `lut_diff`, `lut_bank_size`, `lut_size`, `lut_bits`); register layout differs for 10-bit (`DISP_GAMMA_LUT_*`) vs 12-bit (`DISP_GAMMA_LUT_12BIT_*` plus `LUT1`); DT match selects `mt8173`, `mt8183`, or `mt8195` data.
- Dependencies/integration: uses DRM gamma state (`state->gamma_lut`, `drm_color_lut_extract`), CMDQ/MMIO helpers (`mtk_ddp_write`), and optional common dither programming via `mtk_dither_set_common`; exported helpers are meant to be called by CRTC/DDP orchestration code.
- Risks: LUT programming assumes the blob matches hardware `lut_size`; `lut_diff` mode stores deltas between adjacent entries and relies on hardware interpreting descending LUTs correctly; descending detection call passes `lut_size - 1`, which makes the helper compare entry 0 with index `lut_size - 2`, a suspicious off-by-one.
- Study notes: the main logic is `mtk_gamma_set()`: bank switching, 10/12-bit packing, optional differential encoding, LUT type flagging, LUT enable, and relay disable.
