# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_reg.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_reg.h`
- Purpose: register offsets, interrupt bits, and core decoder hardware constants.
- Important symbols: IRQ masks (`BIT_INQST_MASK_*`), `MTK_JPEG_BLOCK_MAX`, `MTK_JPEG_DCTSIZE`, and all `JPGDEC_REG_*` offsets including 34-bit extension registers.
- Dependencies: consumed by decoder HW implementation.
- Integration role: hardware register map for all decoder register writes/reads.
- Risks: no field masks beyond interrupts; many callers hardcode masks locally, so register semantics are split across files.
- Study notes: presence of `_EXT` registers confirms >32-bit DMA address support on some variants.
