# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.h`
- Purpose: prototype header for the Exynos3250 JPEG backend.
- Important symbols: declarations for reset, raw-format setup, DMA addresses, stride/offset, timer, scaling, and IRQ status helpers.
- Dependencies/integration: included by `jpeg-core.c` and the backend C file.
- Risks/study notes: visible declaration drift exists: `exynos3250_jpeg_outform_raw()` and `exynos3250_jpeg_set_timer_status()` are declared here, but the shown implementation uses `exynos3250_jpeg_output_raw_fmt()` and has no `set_timer_status()` definition.
