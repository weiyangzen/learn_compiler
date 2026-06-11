# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.c`
- Purpose: main V4L2 mem2mem JPEG codec driver covering encode/decode formats, quantization/Huffman tables, JPEG header parsing, queue/control/ioctl handling, variant-specific run paths, IRQ handlers, probe/remove, and runtime PM.
- Important symbols: `sjpeg_formats[]`, `qtbl_*`/`hdctbl*`/`hactbl*`, `s5p_jpeg_parse_hdr`, `s5p_jpeg_find_format`, `s5p_jpeg_try_fmt_*`, `s5p_jpeg_s_fmt`, `s5p_jpeg_device_run`, `exynos4_jpeg_device_run`, `exynos3250_jpeg_device_run`, the three IRQ handlers, and `s5p_jpeg_variant` instances.
- Dependencies/integration: orchestrates vb2 DMA-contig, v4l2-m2m, per-file controls, and backend-specific register helper APIs from `jpeg-hw-*.c`. Two video nodes are registered: encoder and decoder.
- Risks/study notes: decode path parses user-provided JPEG headers in kernel context and supports baseline-style structures only from what is visible here. Many raw formats are modeled as a single contiguous vb2 plane even when logically planar. Variant quirks are substantial: Exynos4 subsampling downgrades, Exynos3250 crop/downscale limits, Exynos5433 table parsing, and resolution-change events that require userspace STREAMOFF/STREAMON handling.
