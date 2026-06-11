# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.h`
- Purpose: exports the JPEG parse entry point.
- Important symbols: `mtk_jpeg_parse(struct mtk_jpeg_dec_param *param, u8 *src_addr_va, u32 src_size)`.
- Dependencies: includes `mtk_jpeg_dec_hw.h` because the parser fills `struct mtk_jpeg_dec_param`.
- Integration role: thin boundary between raw bitstream memory and the derived decoder configuration.
- Risks: none in the header itself beyond tight coupling to decoder-HW data structures.
- Study notes: this module exposes a boolean success/failure interface only, not detailed parse error reporting.
