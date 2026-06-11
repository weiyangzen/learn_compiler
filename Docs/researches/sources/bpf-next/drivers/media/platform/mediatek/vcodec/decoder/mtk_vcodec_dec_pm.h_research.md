# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.h`
- Purpose: decoder PM API declaration header.
- Important symbols: `mtk_vcodec_init_dec_clk()`, `mtk_vcodec_dec_enable_hardware()`, `mtk_vcodec_dec_disable_hardware()`.
- Dependencies/integration: thin surface used by driver/HW/backend code.
- Risks/study notes: semantics are heavier than the header suggests because they also manage locking and IRQ state.
