# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.h`
- Purpose: public decoder-HW interface and decode parameter/data structures shared by parser and runtime code.
- Important symbols: `struct mtk_jpeg_dec_param` carries parsed JPEG dimensions, sampling, quant table ids, computed strides, plane sizes, DMA grouping, and destination format; `struct mtk_jpeg_bs` and `struct mtk_jpeg_fb` describe input/output DMA buffers.
- Dependencies: includes vb2 core and register definitions from `mtk_jpeg_dec_reg.h`.
- Integration role: this is the ABI between parse stage (`mtk_jpeg_parse`) and hardware programming (`mtk_jpeg_dec_set_config`).
- Risks: result enum values are sparse (`ERROR_UNKNOWN = 6`), so callers must not assume dense numbering; header exposes many fields that must be initialized in the right order before `mtk_jpeg_dec_fill_param()`.
- Study notes: `MTK_JPEG_COMP_MAX` is fixed at 3, so this code path is limited to 1-component grayscale or 3-component JPEGs.
