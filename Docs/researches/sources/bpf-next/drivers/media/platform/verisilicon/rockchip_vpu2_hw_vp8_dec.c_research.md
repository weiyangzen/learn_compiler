# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_vp8_dec.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_vp8_dec.c`
Purpose: programs VDPU2 for stateless VP8 decode, including partition layout, loop filter, segmentation, quantization, and reference management.

Important symbols/configuration: the file defines raw register offsets plus `struct hantro_reg` descriptors used by `hantro_reg_write()`. `cfg_lf()`, `cfg_qp()`, `cfg_parts()`, `cfg_tap()`, `cfg_ref()`, and `cfg_buffers()` each map one VP8 syntax area into registers or DMA addresses. `cfg_parts()` is the critical bitstream parser-side logic: it computes aligned control-partition and DCT partition base addresses/start bits from `first_part_size`, `first_part_header_bits`, and `dct_part_sizes`. `rockchip_vpu2_vp8_dec_run()` also performs a codec reset before register programming because prior internal state corrupts multi-instance decoding.

Dependencies/integration: depends on V4L2 VP8 stateless frame controls, `hantro_vp8_prob_update()`, `hantro_vp8_dec_mc_filter`, segment/probability DMA buffers in `ctx->vp8_dec`, and the generic reset hook in `ctx->codec_ops`.

Risks/study notes: the explicit reset is a hardware workaround and functionally important. Partition address math uses `DEC_8190_ALIGN_MASK`; off-by-one/alignment errors here would be catastrophic. Missing refs fall back to the destination buffer and only emit debug logs.
