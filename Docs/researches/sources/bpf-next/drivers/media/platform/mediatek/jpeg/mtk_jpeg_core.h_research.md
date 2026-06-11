# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_core.h

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_core.h`
- Purpose: shared core header defining MediaTek JPEG device/context/variant structures and constants.
- Important symbols: queue/format flags, size/time-out constants, `enum mtk_jpeg_ctx_state`, `struct mtk_jpeg_variant`, per-buffer `struct mtk_jpeg_src_buf`, multicore hardware abstractions `struct mtk_jpegenc_comp_dev` / `struct mtk_jpegdec_comp_dev`, top-level `struct mtk_jpeg_dev`, per-context `struct mtk_jpeg_ctx`.
- Dependencies: V4L2 core/fh/vb2 types and decoder parameter definitions from `mtk_jpeg_dec_hw.h`.
- Integration role: this is the central contract tying together the main core, parser, and per-hardware-block encode/decode helpers. Variant objects in `mtk_jpeg_core.c` populate these fields to specialize behavior per SoC.
- Risks/study notes: `struct mtk_jpeg_src_buf` is used for more than source buffers in multicore worker code, so readers should track usage carefully. The header also shows the design intent: one common mem2mem front-end with pluggable format tables, qops, m2m ops, and optional multicore worker paths.
