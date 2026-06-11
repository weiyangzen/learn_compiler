# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_cmn_drv.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_cmn_drv.h`
- Purpose: shared vcodec core types for decoder/encoder/common code.
- Important symbols: queue roles (`enum mtk_q_type`), register-base indices (`enum mtk_hw_reg_idx`), clock/PM structs, `enum mtk_instance_state`, `enum mtk_fmt_type`, `struct mtk_video_fmt`, and `struct mtk_q_data`.
- Dependencies/integration: sits below both decoder and encoder drivers, binding V4L2 queue state to SoC register layout and PM bookkeeping.
- Risks/study notes: `enum mtk_hw_reg_idx` mixes decoder and encoder base indices in one namespace, so consumers must know which subset is valid.
