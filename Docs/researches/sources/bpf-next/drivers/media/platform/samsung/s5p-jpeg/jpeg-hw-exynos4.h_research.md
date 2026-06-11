# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.h`
- Purpose: prototype header for the Exynos4/5433 JPEG backend.
- Important symbols: declarations for reset, mode, img/stream setup, table selection, and status helpers.
- Dependencies/integration: consumed by `jpeg-core.c`.
- Risks/study notes: header drift is visible here too: `exynos4_jpeg_set_enc_tbl()` is declared but no matching implementation is shown in this subset.
