# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ccorr.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ccorr.c`
Driver for the CCORR color-correction block, providing size/config/start/stop and CTM upload from DRM color-management state. `mtk_ccorr_ctm_set()` is the important path: it converts DRM S31.32 coefficients into hardware fixed-point width selected by SoC match data (`matrix_bits`), then writes five coefficient registers; study this when tracing color-management support.
