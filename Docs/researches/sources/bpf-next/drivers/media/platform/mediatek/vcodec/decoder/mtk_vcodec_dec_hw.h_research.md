# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.h`
- Purpose: declarations for decoder hardware-subdevice PM/IRQ state.
- Important symbols: register constants (`VDEC_HW_ACTIVE_ADDR`, `VDEC_IRQ_CFG_REG`, etc.), `IS_SUPPORT_VDEC_HW_IRQ()`, `enum mtk_vdec_hw_reg_idx`, and `struct mtk_vdec_hw_dev`.
- Dependencies/integration: used by hardware probe and decoder PM code.
- Risks/study notes: LAT_SOC intentionally has no IRQ according to `IS_SUPPORT_VDEC_HW_IRQ()`; consumers must special-case it.
