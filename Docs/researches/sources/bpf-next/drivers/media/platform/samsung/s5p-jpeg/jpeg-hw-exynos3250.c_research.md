# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.c`
- Purpose: Exynos3250/5420-style JPEG register programming backend for reset, DMA issue counts, format selection, addresses/strides/offsets, quant/Huffman selection, scaling, timer, interrupts, and start/restart.
- Important symbols: `exynos3250_jpeg_reset`, `*_input_raw_fmt`, `*_output_raw_fmt`, `*_imgadr`, `*_stride`, `*_offset`, `*_dec_scaling_ratio`, `*_interrupts_enable`, `*_compressed_size`.
- Dependencies/integration: called from `exynos3250_jpeg_device_run()` and `exynos3250_jpeg_irq()` in `jpeg-core.c`; register definitions come from `jpeg-regs.h`.
- Risks/study notes: format programming is large switch logic keyed by V4L2 fourcc; any missing case becomes silent default-zero register values. Reset/power-on sequences rely on polling with fixed iteration bounds. Scale factor API only accepts power-of-two style ratios 1/2/4/8.
