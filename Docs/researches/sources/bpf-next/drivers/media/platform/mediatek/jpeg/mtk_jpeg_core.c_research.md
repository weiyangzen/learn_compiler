# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_core.c

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_core.c`
- Purpose: main V4L2 mem2mem core for MediaTek JPEG encode/decode, covering format negotiation, controls, buffer management, runtime PM, IRQ completion, and both single-core and multi-core scheduling models.
- Important symbols: format tables `mtk_jpeg_enc_formats[]` / `mtk_jpeg_dec_formats[]`; context state machine `MTK_JPEG_INIT/RUNNING/SOURCE_CHANGE`; queue ops `mtk_jpeg_*_qops`; device-run functions for encode/decode and multicore workers; variant descriptors `mt8173_jpeg_drvdata`, `mtk_jpeg_drvdata`, `mtk8195_*`.
- Dependencies: V4L2 mem2mem, `vb2_dma_contig`, runtime PM, bulk clocks, OF match data, parse helper `mtk_jpeg_parse`, and register-level encoder/decoder helper APIs from `mtk_jpeg_enc_hw.h` / `mtk_jpeg_dec_hw.h`.
- Integration role: presents a `/dev/video*` mem2mem interface that switches behavior by SoC variant: single-core IRQ-driven encode/decode on older parts, ordered workqueue plus per-core resource arbitration on MT8195 multicore parts.
- Risks: multicore worker code is substantially more complex than single-core and relies on shared atomic counters plus per-core delayed timeouts. Error handling around worker retries and source-change transitions is subtle. There is also an unused custom `mtk_jpeg_qbuf()` in encoder ioctl ops, while decoder uses it to record bitstream size.
- Study notes: the decoder’s source-change model is important: JPEG header parsing happens at output-buffer queue time, and capture queue format is updated only after the event/STREAMOFF handshake. For encoder study, controls of interest are restart interval, quality, and APP1/EXIF enablement.
