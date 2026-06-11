# Research: sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_hw.c`
- Purpose: low-level MediaTek JPEG decoder HW driver plus probe/IRQ/runtime-power glue for the decode engine.
- Important symbols: `mtk_jpeg_dec_fill_param()` derives output format, MCU/block geometry, DMA grouping, strides, and plane sizes from parsed JPEG sampling factors; `mtk_jpeg_dec_set_config()` programs all decode registers from `mtk_jpeg_dec_param`, bitstream, and framebuffer metadata; IRQ path uses `mtk_jpeg_dec_get_int_status()`, `mtk_jpeg_dec_enum_result()`, `mtk_jpeg_dec_reset()`, and `mtk_jpeg_dec_start()`.
- Dependencies: V4L2 mem2mem/vb2 APIs, platform/OF/PM runtime/clk APIs, register constants from `mtk_jpeg_dec_reg.h`, and core types from `mtk_jpeg_core.h`.
- Integration role: sits between JPEG header parsing and the higher-level mem2mem scheduler; the parsed `mtk_jpeg_dec_param` is consumed here to configure hardware and finalize payload sizes on completion.
- Risks: many helpers log alignment failures but still continue writing registers; IRQ handler warns on non-EOF but still marks buffers done; output ordering depends on `frame_num`/`last_done_frame_num` queue logic; timeout and IRQ paths both manually unwind clocks/PM state and must stay consistent.
- Study notes: color handling is driven by packed sampling signatures (`MTK_JPEG_COLOR_*`), grayscale is special-cased in DU membership, and 34-bit DMA support is handled by separate `_EXT` registers via `FIELD_PREP(MTK_JPEG_ADDR_MASK, upper_32_bits(...))`.
