# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.c`
- Purpose: minimal JPEG header parser that extracts SOF0 image metadata and then asks decoder math code to derive hardware parameters.
- Important symbols: `mtk_jpeg_do_parse()` scans marker stream, only meaningfully interprets `JPEG_MARKER_SOF0`, and fills `pic_w`, `pic_h`, `comp_num`, `comp_id[]`, `sampling_*[]`, and `qtbl_num[]`; `mtk_jpeg_parse()` wraps parse + `mtk_jpeg_dec_fill_param()`.
- Dependencies: Linux JPEG marker constants from `<media/jpeg.h>` and decoder parameter logic from `mtk_jpeg_dec_hw.h`.
- Integration role: front-end validation/parsing step before the hardware block can be configured.
- Risks: supports baseline SOF0 only; segment skipping is byte-by-byte and permissive; parse failures are generic `false`; no deep validation of Huffman/quant tables or scan structure is done here.
- Study notes: the parser intentionally ignores most markers and treats restart/SOI/EOI/TEM as no-payload markers.
