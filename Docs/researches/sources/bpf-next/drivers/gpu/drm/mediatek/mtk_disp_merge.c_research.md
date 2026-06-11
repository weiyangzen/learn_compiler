# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_merge.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_merge.c`
- Purpose: driver for the display merge block that can either buffer a single input or merge left/right inputs into one output stream.
- Important symbols/config: `mtk_merge_advance_config()` selects among `CFG_10_10_1PI_2PO_BUF_MODE`, `CFG_10_10_2PI_2PO_BUF_MODE`, and `CFG_11_10_1PI_2PO_MERGE`; DT booleans `mediatek,merge-fifo-en` and `mediatek,merge-mute` enable FIFO tuning and mute register handling.
- Dependencies/integration: used by the DDP path and especially by the OVL adaptor; relies on CMDQ writes, optional async clock/reset, and exposes `mode_valid` to gate modes based on clock and estimated prefetch bandwidth.
- Risks: `mode_valid()` divides by `mode->vtotal - mode->vsync_end` and assumes valid timings with nonzero VBP; `vrefresh`/`bpc` arguments are unused; async reset is only done on non-CMDQ stop paths.
- Study notes: the FIFO thresholds are hard-coded heuristic values for a 594 MHz MMSYS clock, so this file mixes strict register programming with policy about acceptable bandwidth.
