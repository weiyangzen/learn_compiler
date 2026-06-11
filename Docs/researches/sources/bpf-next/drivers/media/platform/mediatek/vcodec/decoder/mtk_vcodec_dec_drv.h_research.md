# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.h`
- Purpose: decoder-private master header describing platform data, context objects, and device state.
- Important symbols: capability bitmasks (`MTK_VDEC_FORMAT_*`, `MTK_VCODEC_INNER_RACING`, `MTK_VDEC_IS_SUPPORT_10BIT`), `struct vdec_pic_info`, `struct mtk_vcodec_dec_pdata`, `struct mtk_vcodec_dec_ctx`, and `struct mtk_vcodec_dec_dev`.
- Dependencies/integration: ties common driver types, firmware abstraction, debugfs, utility helpers, and message-queue support into one decoder-specific object model.
- Risks/study notes: many helpers assume `type` is the first field of `mtk_vcodec_dec_ctx`; device state mixes main-node and subdevice concerns, so reading code requires tracking `is_subdev_supported` carefully.
