# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.c`
- Purpose: low-level MediaTek JPEG encoder HW driver plus probe/IRQ/runtime-power handling.
- Important symbols: quality lookup table `mtk_jpeg_enc_quality[]`; core ops `mtk_jpeg_enc_reset()`, `mtk_jpeg_enc_start()`, `mtk_jpeg_enc_get_file_size()`, `mtk_jpeg_set_enc_src()`, `mtk_jpeg_set_enc_dst()`, and `mtk_jpeg_set_enc_params()`.
- Dependencies: vb2 DMA-contig APIs for source/destination addresses, V4L2 mem2mem APIs, platform/clk/PM runtime, and types from `mtk_jpeg_core.h`.
- Integration role: encoder counterpart to decoder HW code, translating V4L2 context state into register programming and final encoded byte count.
- Risks: 34-bit destination end-address programming uses `addr_ext + size`, which assumes extension semantics compatible with simple arithmetic; IRQ path treats any non-DONE interrupt as warning but still completes buffers; timeout and IRQ unwind logic mirror each other and must remain aligned.
- Study notes: supported input formats are effectively driven by `ctx->out_q.fmt->fourcc` and `hw_format`; quality setting is quantized to a small hardware-supported table rather than arbitrary user values.
