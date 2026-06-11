# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.h`
- Purpose: declaration of interrupt wait helper and the common interrupt-received reason bit.
- Important symbols: `MTK_INST_IRQ_RECEIVED` and `mtk_vcodec_wait_for_done_ctx()`.
- Dependencies/integration: included by decode PM/HW and likely encoder paths.
- Risks/study notes: minimal header; semantics live entirely in the implementation and context structs.
