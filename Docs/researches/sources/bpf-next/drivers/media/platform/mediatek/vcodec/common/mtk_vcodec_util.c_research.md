# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.c`
- Purpose: shared low-level helpers for register access, DMA memory allocation, current-context tracking, and debug globals.
- Important symbols: `mtk_vcodec_get_reg_addr()`, `mtk_vcodec_write_vdecsys()`, `mtk_vcodec_mem_alloc/free()`, `mtk_vcodec_set_curr_ctx()`, and `mtk_vcodec_get_curr_ctx()`.
- Dependencies/integration: used by decode paths and likely encoder paths; `regmap` vs direct MMIO split matches the two register layouts introduced in decoder probe.
- Risks/study notes: `mtk_vcodec_mem_alloc/free()` also depend on the “type at offset 0” layout trick; alloc uses `dma_alloc_attrs(...DMA_ATTR_ALLOC_SINGLE_PAGES)` but free uses `dma_free_coherent`, so the exact DMA API pairing is worth scrutiny.
