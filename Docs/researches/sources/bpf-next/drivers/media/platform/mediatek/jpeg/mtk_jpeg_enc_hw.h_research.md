# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_enc_hw.h`
- Purpose: encoder register bits/constants, quality codes, and exported HW entry points.
- Important symbols: interrupt/CTRL bits, hardware quality enumerations, register offsets (`JPEG_ENC_*`), and `struct mtk_jpeg_enc_qlt`.
- Dependencies: `mtk_jpeg_core.h` for context definitions.
- Integration role: shared contract between encoder runtime code and low-level register programming.
- Risks: typo `JEPG_ENC_YUV_FORMAT_NV21` is visible in a define; harmless if used consistently, but easy to propagate.
- Study notes: output byte count is derived from DMA pointer registers rather than a dedicated size register.
