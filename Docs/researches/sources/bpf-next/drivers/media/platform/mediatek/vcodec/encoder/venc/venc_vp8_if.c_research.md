# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_vp8_if.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_vp8_if.c`
- Purpose: VP8 codec-specific encoder backend implementing `venc_common_if`.
- Important symbols/configuration: `venc_vp8_inst`, `vp8_enc_alloc_work_buf()`, `vp8_enc_encode_frame()`, and `vp8_enc_compose_one_frame()`. The compose step prepends the VP8 frame tag (`ac_tag`) plus separately generated bitstream header before payload.
- Dependencies: encoder VPU helpers, IRQ wait helpers, firmware-described work buffers, hardware registers for frame/header sizes.
- Integration role: selected by `venc_if_init()` for `V4L2_PIX_FMT_VP8`; maps generic encode operations onto VP8-specific firmware/hardware behavior.
- Risks: output assembly relies on memmoving payload to make room for header/tag, so bitstream buffer sizing must be sufficient. Temporal scalability is just a mode bit in this subset and must be set before full encoder config. Unlike H.264, all nonzero-sized buffers are AP-allocated.
- Study notes: no separate sequence-header mode here; only frame encoding is exposed.
