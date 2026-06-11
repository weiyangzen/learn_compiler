# Research: sources/bpf-next/drivers/media/platform/renesas/rcar_jpu.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar_jpu.c`
- Purpose: V4L2 mem2mem JPEG encoder/decoder for Renesas JPU, exposing separate encoder and decoder video nodes over one shared hardware block.
- Important symbols: `struct jpu_fmt`/`jpu_formats[]` describe JPEG and NV12/NV16 layouts; `jpeg_hdrs`, quantization/Huffman tables, and `jpu_generate_hdr()` build encoder output headers; `jpu_parse_hdr()` validates decoder input and extracts width/height/subsampling.
- Core flow: format negotiation is split by `ctx->encoder`; `jpu_device_run()` configures either encode or decode register sets, starts the job, and `jpu_irq_handler()` finalizes buffers, computes JPEG payload size on encode, and resets hardware after completion.
- Dependencies/integration: uses V4L2 mem2mem, `videobuf2-dma-contig`, clock/reset-less runtime via explicit `clk_prepare_enable()`, and JPEG helper constants from `media/jpeg.h`.
- Risks: decode path trusts lightweight header parsing before queueing; encode/decode share one `jpu->curr` and one hardware engine, so ordering and IRQ cleanup are central; open/release clock reference counting must stay matched. `jpu_open()` rollback visibly skips `v4l2_m2m_ctx_release()` on failure after context init.
- Study notes: read `__jpu_try_fmt()` for queue contract, then `jpu_buf_queue()` for decoder validation, then `jpu_device_run()` and `jpu_irq_handler()` for hardware protocol.
