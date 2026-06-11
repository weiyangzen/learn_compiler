# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_base.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_base.h`
- Purpose: defines the abstract decoder backend interface `struct vdec_common_if`.
- Important symbols/configuration: function pointers `init`, `decode`, `get_param`, `deinit`; this is the contract all codec-specific decoder backends implement.
- Dependencies: uses `struct mtk_vcodec_dec_ctx`, `struct mtk_vcodec_mem`, `struct vdec_fb`, and `enum vdec_get_param_type` from decoder-side headers.
- Integration role: `vdec_drv_if.c` selects one `vdec_common_if` implementation per codec and routes public decode calls through it.
- Risks: interface changes ripple across all decoder implementations and their call sites.
- Study notes: this is the decoder counterpart to encoder-side `venc_common_if`.
