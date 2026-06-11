# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.h`
- Purpose: core encoder data-model header for device/context/platform data.
- Important symbols/configuration: `struct mtk_vcodec_enc_pdata`, `enum mtk_encode_param`, `struct mtk_enc_params`, `struct mtk_vcodec_enc_ctx`, and `struct mtk_vcodec_enc_dev`; helper macros `MTK_ENC_CTX_IS_EXT` and `MTK_ENC_IOVA_IS_34BIT`.
- Dependencies: common MediaTek codec utility/debug/firmware headers.
- Integration role: central shared type definition for the entire encoder stack.
- Risks: `mtk_vcodec_enc_ctx` mixes V4L2 state, interrupt wait state, work items, and firmware linkage; misuse across threads can race. `uses_ext` and `uses_34bit` materially change the IPC ABI.
- Study notes: encoder contexts keep `vpu_inst` as opaque `void *`; actual typed access happens in VPU helper/backend files.
