# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_aal.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_aal.c`
Driver for the AAL block, here used for size programming and optional gamma LUT upload depending on SoC match data. Important symbols are `mtk_aal_config()`, `mtk_aal_gamma_get_lut_size()`, and `mtk_aal_gamma_set()`; integration is via the component framework and the DDP vtable, with notable details that gamma is only enabled on some compatibles and LUT writes use direct MMIO rather than CMDQ.
