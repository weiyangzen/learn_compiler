# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.c`
- Purpose: Exynos4/5433-style JPEG register backend for reset, mode selection, image/output format, interrupt enable, stream/frame addresses, table selection, and decoded format/status access.
- Important symbols: `exynos4_jpeg_sw_reset`, `exynos4_jpeg_set_enc_dec_mode`, `__exynos4_jpeg_set_img_fmt`, `__exynos4_jpeg_set_enc_out_fmt`, `exynos4_jpeg_set_interrupt`, `exynos4_jpeg_set_frame_buf_address`, `exynos4_jpeg_get_stream_size`.
- Dependencies/integration: used by `exynos4_jpeg_device_run()` and `exynos4_jpeg_irq()` in `jpeg-core.c`; supports both classic Exynos4 and Exynos5433 with version-dependent bit encodings.
- Risks/study notes: image format and encoded-output format programming are multiplexed through shared registers, so call ordering matters. Only the formats visible in the switch are supported here; unsupported fourccs leave whatever default bits survive masking.
